### dotnet pack

```
# https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-pack?tabs=netcore2x
$location = "C:\web\qqq\"
$outputFolder = "$location\build\nuget\"
$packageSource = "http://nugetgallery.qqq.com"
$apiKey = "qqqq-qqq-qqq-qqqq-qqqqqqq"

function CreateNugetPackage($location) {
    Set-Location $location
    dotnet pack --include-symbols -c Release --output $outputFolder --verbosity m
}
function PushNugetPackage($location) {
    $nupkg = GetNupkgFile($location);
    nuget push $nupkg.FullName $apiKey -Source $packageSource    
}

function GetNupkgFile($outputFolder) {
    $items = Get-ChildItem $outputFolder | Where-Object -FilterScript { $_.Extension -eq ".nupkg"}
    if ($items.Length -gt 0) {
        $nupkg = $items[0];
        Write-Host $nupkg.Name
        return $nupkg
    }    
    else {
        throw ".nupkg file could not be found."
    }
}

CreateNugetPackage($location)
PushNugetPackage($outputFolder)
```

* * * 
### C#
* https://github.com/reyou/Ggg.Csharp/wiki/NuGet