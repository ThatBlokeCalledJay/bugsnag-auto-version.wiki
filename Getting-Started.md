# This page is still actively being updated

## Json Property Path
Simply specify the property path as you would in javascript.  

```json
{
    "MyProperty":"TheValueToUpdate"
}
```

To target the above property `MyProperty` and update it's value, you would set `MyProperty` as your Property Path.
  
### Nested objects

```json
{
    "Property1": "Value1",
    "MyNestedObject": {
        "MyProperty": "TheValueToUpdate"
    }
}
```

In the above example, you would target `MyProperty` the same as you would in javascript `MyNestedObject.MyProperty` You don't have to stop there, you can access properties on objects nested much deeper than that.
  
### Nested objects and arrays

```json
{
    "Property1": "Value1",
    "MyNestedObject": {
        "NestedProperty": [
            {
                "Key": "Value1"
            },
            {
                "Key": "Value2"
            },
            {
                "Key": "Value3"
            }
        ]
    }
}
```

In the above example, let's say you wanted to target the second instance of `Key` and update it's value. Again, as with javascript, you would specify the property path and an array index like so `MyNestedObject.NestedProperty[1].Key`

## Version Masks

## Notify Bugsnag



### Setting a Source Control Provider

#### Supported Source Control Providers

If you use a supported source control provider e.g. GitHub, Bugsnag can provide you with some really useful, additional [features and information](https://docs.bugsnag.com/product/releases/releases-dashboard/). Setting this up Bugsnag Notify up couldn't be easier.

![Repo Info Git](https://thatblokecalledjay.blob.core.windows.net/public-images/bn/repo-fields-git.png)

The first thing you may notice after setting this up is, you get some funky new links on your release cards, pointing back to your repo and the associated commit. 

![Bgsnag Release GitHub](https://thatblokecalledjay.blob.core.windows.net/public-images/bn/bugsnag-release-git.png)
  
>For more help on this subject, you can checkout [Bugsnag's docs](https://bugsnagbuildapi.docs.apiary.io/#/introduction/source-control).

This is very cool, but unfortunately, Azure DevOps Git repos aren't supported by Bugsnag.  
  
But wait...

#### The Unofficial "Azure DevOps Git" Provider
As previously stated, Bugsnag doesn't support Azure DevOps Git as a source control provider, that's not to say they never will. If it means as much to you guys, as it does to me, you should probably let them know. In the meantime, Bugsnag Notify can offer a half-way solution in the form of the `Azure DevOps Git (unofficial)` provider.  

Using this provider, you can see from my Dashboard, Bugsnag is still asking me to provide source control information. 'Add links to source control'

![Source Control Provider](https://thatblokecalledjay.blob.core.windows.net/public-images/bn/bugsnag-release-azgit.png)

but if you drill into the release, you will see, on the Metadata card, a link to my repo and the commit this release is associated with.

![DevOps Git Commit Meta](https://thatblokecalledjay.blob.core.windows.net/public-images/bn/bugsnag-meta.png)

We may not be able to get the full feature-set using a DevOps repo, but we can still link a bug, to a release, to a commit, and this is what counts when tracking down the origin of a bug.  

To set this up, choose `Azure DevOps Git (unofficial)` from the Source Control Provider list, and fill in the required fields as you would for a supported provider, obviously using your DevOps repo url. For my Revision value, I have chosen to use the [predefined build variable](https://docs.microsoft.com/en-us/azure/devops/pipelines/build/variables?view=azure-devops&tabs=yaml) `Build.SourceVersion` which is basically the commit id that triggered the pipeline.

![Source Control Provider](https://thatblokecalledjay.blob.core.windows.net/public-images/bn/repo-fields.png)

The setup is pretty much the same as it would be for GitHub or BitBucket, the difference is, as you've seen above, how the information is used and what Bugsnag does with it. Bugsnag Notify as taking the repository information, generating a url which points back to our commit, and passes it to Bugsnag as metadata.