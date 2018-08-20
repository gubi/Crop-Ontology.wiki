Both local and remote environments need the [App Engine Java SDK](https://cloud.google.com/appengine/docs/standard/java/download) and the [Crop Ontology](https://github.com/bioversity/Crop-Ontology) sources.<br />

<br />

> #### Note
> The official `appengine-java-sdk-1.9.64` **has a bug** when it recognizes the java version > 6.<br />
> This produces a lot of errors during the execution and the app will not launch.<br />
> Please follow [this repository](https://github.com/gubi/Google-App-Engine-1.9.64-FIXES) for fixed version.<br />
> The issue is also reported [here](https://issuetracker.google.com/112668024).<br />
>
> So, if you have Java v.8 please clone the fixed one instead:
> ``` shell
> $ git clone https://github.com/gubi/Google-App-Engine-1.9.64-FIXES.git
> ```
<br />
<br />

In a local terminal, or in a Google Cloud Shell, type following commands:
##### Download the App Engine Java SDK
``` shell
$ wget https://storage.googleapis.com/appengine-sdks/featured/appengine-java-sdk-1.9.64.zip
```
##### Unzip and remove the archive
``` shell
$ unzip appengine-java-sdk-1.9.64.zip && rm appengine-java-sdk-1.9.64.zip
$ mv appengine-java-sdk-1.9.64 appengine-sdk
```
##### Clone this repo
``` shell
$ git clone https://github.com/bioversity/Crop-Ontology.git
```

<br />


---


# Run locally
After download the `appengine-sdk` (remember the [patched version](https://github.com/gubi/Google-App-Engine-1.9.64-FIXES)), rest in the same directory that contains it type in the terminal:<br />
### Run
``` shell
$ sh appengine-sdk/bin/dev_appserver.sh --port=3000 Crop-Ontology
```


# Run on Google Cloud
Open a Google Cloud Shell and type following commands:
### Deploy
``` shell
$ sh appengine-sdk/bin/appcfg.sh update Crop-Ontology
```

