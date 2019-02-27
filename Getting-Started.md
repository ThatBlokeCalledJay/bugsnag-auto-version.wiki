# Auto-increment Bugsnag's AppVersion

### Quick Start

**Choose your json file**  
Select the json file which contains Bugsnag's AppVersion property, this will most probably be one of your appsettings files, this file can be navigated to by clicking on the [...] button.

**Define your AppVersion property path**  
This tells Bugsnag Auto Version where in your json object to locate Bugsnag's AppVersion property. You set the path to your property as you would in javascript when targeting an object's properties. For example, if your Bugsnag settings section looks like this  

```json
}
  "Bugsnag": {
    "ApiKey": "my-super-official-bugsnag-api-key",
    "AppVersion": "1.0.0",
    "AutoCaptureSessions": true
}
```

To target the property `AppVersion` and update it's value, you would set `Bugsnag.AppVersion` as your Property Path.

**Set a version mask**

Decide which segment of your version number you want to automate. Though you can automate the Major, Minor and Patch segments, it is suggested you only automate the patch value, and keep control of you major and minor values manually. Setting a segment's value with $ informs BAV that this segment is to be automated.  

If you wanted to automate your patch value, your mask would look like so: **0.0.$**

> Your mask needs to be in a valid version number format: x.x.x where x is an integer or a $ symbol  

BAV only cares about the masked segments ( $ ), the other segments will be ignored. With that in-mind, a valid version format still needs to be provided.

**Setup your version variable**  
Provide the name of a variable you have configured under your build pipelines Variables Tab, this variable will hold, and be updated with the current AppVersion after every build . This should be initiated to Bugsnag's current AppVersion, or if you're just starting out, something like: **1.0.0**

**Provide An Azure Devops PAT**  
Provide a[DevOps personal access token](https://docs.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate?view=vsts). The minimum permissions required for your Personal Access Token are **Build:** Read & Execute.


**Example configuration**  
  
![Example Setup](https://thatblokecalledjay.blob.core.windows.net/public-images/bav/example-fields.png)

#### Notify bugsnag, right here, right now... or not!

Once you've taken care of the whole AppVersion incrementing situation, you can decide if you want to notify Bugsnag of your release directly from this task by checking `Notify Bugsnag`.  

But wait, this is a build pipeline? Sure, if this is a little premature for your CD\CI pipeline, skip forward to the **"Notify Bugsnag Further Up stream"** sections)

**Example configuration**

![Notify Fields](https://thatblokecalledjay.blob.core.windows.net/public-images/bav/notify-fields.png)

> Checkout Bugsnag's [API docs](https://bugsnagbuildapi.docs.apiary.io/) for more information on the above fields

##### Include source control information

**Supported Source Control Providers**  

If you use a supported source control provider e.g. GitHub, Bugsnag can provide you with some really useful, additional [features and information](https://docs.bugsnag.com/product/releases/releases-dashboard/). Setting this up Bugsnag Notify up couldn't be easier.

![Repo Info Git](https://thatblokecalledjay.blob.core.windows.net/public-images/bn/repo-fields-git.png)

The first thing you may notice after setting this up is, you get some funky new links on your release cards, pointing back to your repo and the associated commit. 

![Bgsnag Release GitHub](https://thatblokecalledjay.blob.core.windows.net/public-images/bn/bugsnag-release-git.png)
  
>For more help on this subject, you can checkout [Bugsnag's docs](https://bugsnagbuildapi.docs.apiary.io/#/introduction/source-control).

This is very cool, but unfortunately, Azure DevOps Git repos aren't supported by Bugsnag.  
  
But wait...

**The Unofficial "Azure DevOps Git" Provider**  

As previously stated, Bugsnag doesn't support Azure DevOps Git as a source control provider, that's not to say they never will. If it means as much to you guys, as it does to me, you should probably let them know. In the meantime, Bugsnag Notify can offer a half-way solution in the form of the `Azure DevOps Git (unofficial)` provider.  

Using this provider, you can see from my Dashboard, Bugsnag is still asking me to provide source control information. 'Add links to source control'

![Source Control Provider](https://thatblokecalledjay.blob.core.windows.net/public-images/bn/bugsnag-release-azgit.png)

but if you drill into the release, you will see, on the Metadata card, a link to my repo and the commit this release is associated with.

![DevOps Git Commit Meta](https://thatblokecalledjay.blob.core.windows.net/public-images/bn/bugsnag-meta.png)

We may not be able to get the full feature-set using a DevOps repo, but we can still link a bug, to a release, to a commit, and this is what counts when tracking down the origin of a bug.  

To set this up, choose `Azure DevOps Git (unofficial)` from the Source Control Provider list, and fill in the required fields as you would for a supported provider, obviously using your DevOps repo url. For my Revision value, I have chosen to use the [predefined build variable](https://docs.microsoft.com/en-us/azure/devops/pipelines/build/variables?view=azure-devops&tabs=yaml) `Build.SourceVersion` which is basically the commit id that triggered the pipeline.

![Source Control Provider](https://thatblokecalledjay.blob.core.windows.net/public-images/bn/repo-fields.png)

The setup is pretty much the same as it would be for GitHub or BitBucket, the difference is, as you've seen above, how the information is used and what Bugsnag does with it. Bugsnag Notify as taking the repository information, generating a url which points back to our commit, and passes it to Bugsnag as metadata.

### Notifying Bugsnag further up-stream.

At this point, BAV has done all it really needs to in the way of incrementing and saving a version number, but it still has one last parting gift to offer in the form of an Output Variable. This variable, which can be accessed the same way as you would an environment variable, contains the newly generated version number.  If you check the `Output Variables` section of the task, you will see the following.

![Output Variable](https://thatblokecalledjay.blob.core.windows.net/public-images/bav/output-var.png)

In the above screen shot, I have filled out `BAV1` for the Reference name, but this can be anything, and is used to identify multiple instances of a task. If you look the value below, `BAV1.BUGSNAG_AUTO_VERSION`, this is the variable name which is holding the newly generated version number. This value is now available to any proceeding tasks, further up-stream.

The general idea now, is to allow the rest of your pipeline tasks to run, and if they are all successful, notify Bugsnag.

**Installing Bugsnag Notify**

You will need to install Bugsnag Auto Version's little sister, [Bugsnag Notify](https://marketplace.visualstudio.com/items?itemName=ThatBlokeCalledJay.thatblokecalledjay-bugsnagnotify). Bugsnag Notify is essentially the whole "Notify Bugsnag" section ,broken out into it's own little extension. It's configured, and works exactly the same as it does in BAV, but with the added advantage, it can be run from anywhere at any time, and all you need to do is provide it with some build information and an AppVersion. 

As BAV has provided us with an environment variable containing the latest AppVersion, we will be able to hand this over to Bugsnag Notify further upstream after all your build tasks have run successfully.

Get [Bugsnag Notify](https://marketplace.visualstudio.com/items?itemName=ThatBlokeCalledJay.thatblokecalledjay-bugsnagnotify) from the marketplace, or check out Bugsnag Notify's [Getting Started](https://github.com/ThatBlokeCalledJay/bugsnag-notify/wiki/Getting-Started) wiki here on GitHub.

### Notifying Bugsnag further up-stream, from a separate pipeline.

You will need to install Bugsnag Auto Version's little sister, [Bugsnag Notify](https://marketplace.visualstudio.com/items?itemName=ThatBlokeCalledJay.thatblokecalledjay-bugsnagnotify). Bugsnag Notify is essentially the whole "Notify Bugsnag" section ,broken out into it's own little extension. It's configured, and works exactly the same as it does in BAV, but with the added advantage, it can be run from anywhere at any time, and all you need to do is provide it with some build information and an AppVersion. 

As BAV has provided us with an environment variable containing the latest AppVersion, we will be able to hand this over to Bugsnag Notify further upstream after all your build tasks have run successfully.

Get [Bugsnag Notify](https://marketplace.visualstudio.com/items?itemName=ThatBlokeCalledJay.thatblokecalledjay-bugsnagnotify) from the marketplace, or check out Bugsnag Notify's [Getting Started](https://github.com/ThatBlokeCalledJay/bugsnag-notify/wiki/Getting-Started) wiki here on GitHub.

Upcoming features of Bugsnag Auto Version
- Variable Group Access

Upcoming features of Bugsnag Notify
- Extract zip files (artifacts)
- Variable Group Access