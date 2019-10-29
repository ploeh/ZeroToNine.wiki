`zero29` is not published to the Chocolatey community gallery, but that doesn't mean you can't use Chocolatey to install it. All you have to do is provide the nuget.org package feed URL as the source, like so:

```
choco install zero29 -s="https://nuget.org/api/v2/"
```