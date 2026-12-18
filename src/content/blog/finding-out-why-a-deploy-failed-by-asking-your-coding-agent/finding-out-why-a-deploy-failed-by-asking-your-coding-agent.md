---
id: R8jr2Hd9jOHSUknQ
title: Finding out why a deploy failed by asking your coding agent
description: The actual messages I sent to Claude Code when my Laravel Cloud deploys went wrong, what it found, and what I don't let it do in production.
date: 2026-12-17
tags: [laravel, laravel-cloud, claude-code, deployment, debugging]
category: ["Dev", "Tips"]
---

_Ad: Laravel gave me $100 in <a href="https://laravel.com/cloud/cloud-writer-program" rel="sponsored">Cloud credits</a> for writing this post, but the views are my own._

> ok, first deployment failed

It was October 27th, the first production deploy of [Practiz](https://practiz.app), my language learning app. I pasted the build log into Claude Code, and that line is all I wrote with it.

I have two Laravel apps on <a href="https://laravel.com/cloud" rel="sponsored">Laravel Cloud</a>, so I have a small collection of these messages now. For this post I went back to the real conversations. These are the messages as I sent them, typos included, and what Claude did with each one.

## "ok, first deployment failed"

The build command I have on Cloud is nothing special:

```bash
composer install --no-dev --optimize-autoloader && npm ci && npm run build && php artisan optimize
```

Everything passed until the last part, and then:

```
Your configuration files could not be serialized because the value at
"scramble.security_strategy.1.scheme" is non-serializable.
```

Scramble is the package that generates my API docs, and this was in its config file:

```php
'security_strategy' => [
    MiddlewareAuthSecurityStrategy::class,
    [
        'middleware' => ['auth', 'auth:*'],
        'scheme' => SecurityScheme::http('bearer'),
    ],
],
```

`php artisan optimize` caches the config by writing all of it into one PHP file. Strings and arrays are fine, but `SecurityScheme::http('bearer')` is an object, and this one can't be written down and read back. My CI never ran `optimize`, so it had no way of knowing. There's no clever reason for that, I just missed it.

Claude named the cause 19 seconds after I pasted the log. To be fair, the error message already tells you which value is the problem. The rest of the work was making sure the fix is safe. It ran `config:cache` on my machine to get the same error. It read Scramble's source and saw that bearer is already the default, so the `scheme` line could just go. It exported the API docs again to make sure they were still the same. Then it wrote this test, and checked that it fails without the fix:

```php
it('keeps every config value cacheable, as the production build caches config', function () {
    $config = config()->all();

    $restored = eval('return '.var_export($config, true).';');

    expect($restored)->toEqual($config);
});
```

The pull request was open in less than three minutes, after all 1,419 tests had passed on my machine.

That proof matters to me for another reason: CI costs money. The full suite took 42 seconds locally, while one round of checks on a pull request is around 7 minutes of GitHub Actions. Guessing a fix, pushing it and waiting to see if it's green means paying for those minutes on every guess. Builds are unlimited on Cloud, but each deploy also runs my migrations, which wakes up a database that I let sleep to save money. I'd rather push once, with a fix I've already seen working.

If your Laravel app uses Pest and your CI doesn't run `optimize`, you can put that test in `tests/Feature` as it is.

## "did I messed up here? should it be just my?"

Five minutes later, same conversation. I was adding the domain, `my.practiz.app`, and I sent a screenshot of my DNS settings with that beautiful sentence.

Yes, I messed up there. I had typed the full domain in the host field, and my DNS provider adds the domain itself. Claude ran `dig` on both names, and the one that existed was:

```
my.practiz.app.practiz.app
```

Well, that's an Inception simulator. It should be just `my`.

## "build failed, and it's from #158"

November 3rd. I had merged pull request #158, the build failed, and I told Claude whose fault it was.

There was no log this time, only a screenshot. Claude looked around, found the [Laravel Cloud CLI](https://laravel.com/cloud/docs/api/cli) on my machine, and asked Cloud itself:

```bash
cloud deployment:list --no-interaction
```

You get JSON back, with a `failureReason` for each deployment. Here's the relevant part of mine:

```json
{
  "status": "build.failed",
  "commitMessage": "Merge pull request #158 ...",
  "failureReason": "... codeload.github.com/symfony/deprecation-contracts/... could not be downloaded (HTTP/2 429)"
}
```

429 is "too many requests". GitHub had refused to give Composer a package, and the build died after 15 seconds. #158 didn't even touch the Composer files. I was blaming a pull request for something that happened before any of its code ran.

The same list had the other thing I needed to know: the deployment before it, #157, had succeeded, and it was still the live one. Cloud only switches to a new version [after its build succeeds](https://laravel.com/cloud/docs/deployments), so a red build looks scary in the dashboard and changes nothing for the people using the app.

![Timeline of three deployments: #157 stays live while the #158 build fails after 15 seconds, until #159 succeeds and replaces it](./deploy-timeline.svg)

So there was nothing to fix or revert. The next pull request, #159, was waiting for its checks anyway. We merged that, it took #158 with it, and Claude kept asking for the list until the new commit said `deployment.succeeded`.

## "No active sessions found."

This one is not my message, it's from my other app, Neveshte. It has a page with all the devices you're logged in on, and in production it was telling logged in people that they had no active sessions. How are you seeing this page then?

No deploy had failed here, and on my machine the page was fine. The issue had four possible causes in it, including a race condition after the Google login, and Brave and Firefox blocking cookies. The first one on the list was much less interesting: check which session driver production is using.

It was `cookie`, and the `sessions` table had zero rows. My page reads that table, so there was nothing to show, for anyone.

I hadn't set it to `cookie`. Cloud [injects some variables](https://laravel.com/cloud/docs/environments) into your environment, and `SESSION_DRIVER=cookie` was one of them. Locally I use `database`, which is exactly why I couldn't see the problem. The values you set yourself win over the injected ones, so I added `SESSION_DRIVER=database`, and redeployed. The issue was closed 28 minutes after it was opened, without changing any code.

![The same devices page with three session settings: local database sessions work, the injected cookie driver leaves the table empty, and a custom database value fixes it](./session-driver.svg)

You can see the injected variables in your environment's settings. Read that list before you launch and compare it with your local `.env`, because nothing will warn you when they're different.

## What I don't let it do

Has Claude ever confidently sent me the wrong way while debugging? Not since it got access to all the proof. In the last two stories, that proof came from production. The same CLI that lists deployments can also delete an application, so what it's allowed to run shouldn't depend on the model behaving well.

If you want to try this, install the CLI and log in:

```bash
npm install -g @laravel/cloud-cli
cloud auth
```

And before you ask it anything, put the limits in Claude Code's `settings.json`. This is the important part of mine:

```json
{
  "permissions": {
    "deny": [
      "Bash(cloud *:delete*)",
      "Bash(cloud *:update*)",
      "Bash(cloud *:create*)",
      "Bash(cloud env*:var*)",
      "Bash(cloud deploy)",
      "Bash(cloud deploy *)"
    ],
    "ask": ["Bash(cloud tinker*)", "Bash(cloud command:run*)"]
  }
}
```

Listing deployments is not in either list. Changing variables, deleting things and deploying are blocked. Running code in production is possible, but I have to approve it each time, with the actual code in front of me.

These rules only match the text of a command, so they're not a sandbox. `cloud new` also creates an application, for example, and nothing above stops it. Run `cloud list`, go through the commands, and block the ones you don't want.

The one thing I would never let it do in production, even if it saves me time, is update any record. So when the question is about data, the query goes inside a read-only transaction. If I approve something stupid, Postgres refuses to write inside it. For the sessions problem, it looks like this:

```bash
cloud tinker <environment-id> --code='DB::transaction(function () {
    DB::statement("SET TRANSACTION READ ONLY");
    dump(config("session.driver"), DB::table("sessions")->count());
});'
```

It protects the database and only inside that transaction, not everything else PHP can do in there, so still read the code before you say yes.

After that, "the last deploy failed, use the cloud CLI to find out why" is enough to start. If the `failureReason` is too short, `cloud deployment:logs` has the output of every step.

And if the problem is in your code, ask it to reproduce the error on your machine before it changes anything. That's how the config problem ended up as a test, and not only as a fix.
