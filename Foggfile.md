* [Example](#example)
* [Overriding the Foggfile](#overriding-the-foggfile)

## Example

The `Foggfile` allows you to save, and version control, the arguments that you would normally supply to the `fogg` command on the CLI. The file is of JSON format and although it should normally be saved at the root of the repository, you can save it else where and specify a `FoggfilePath` to the `fogg` command.

The following is a basic example of the `Foggfile`:

```json
{
    "SubscriptionName": "Azure Subscription Name",
    "Groups": [
        {
            "ResourceGroupName": "basic-rg",
            "Location": "westeurope",
            "TemplatePath": "C:\\path\\to\\template.json",
            "VNetAddress": "10.1.0.0/16",
            "SubnetAddresses": {
                "vm": "10.1.0.0/24"
            }
        }
    ]
}
```

> If the path used for the `TemplatePath` is relative, it must be relative to the Foggfile's location

Assuming this file is saved at the root of your repo, you only need to run:

```powershell
fogg
```

Otherwise, specify the path to the `Foggfile`:

```powershell
fogg -FoggfilePath "C:\path\to\Foggfile"
```

For a description of the parameters, see the table for the [CLI Arguments](https://github.com/Badgerati/Edison/wiki/CLI)


## Overriding the Foggfile

It is possible to override the value in a `Foggfile` with values you specify on the CLI. For example, if your `Foggfile` had a the following: `"SubscriptionName": "Some Azure Sub"`, but you needed a different subscription name of `"Developer Azure Sub"`, then you don't need to alter the file! All you have to do is pass it in on the CLI:

```powershell
fogg -SubscriptionName "Developer Azure Sub"
```

Now Fogg will use the value from the CLI rather than the `Foggfile`.

### Note

It's worth noting that this overriding rule does apply to ResouceGroupName and the others inside the Groups array also. *However*, the value you pass in on the CLI will override *every* value in the Groups array. Ie, the following:

```powershell
fogg -ResourceGroupName "other-rg"
```

Will override every ResourceGroupName in the `Foggfile`. Although this seems bad, it is useful for things like Location - so you can easily change all locations from West Europe to North Europe via:

```powershell
fogg -Location "northeurope"
```