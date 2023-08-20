I mostly create by copying an existing feed to a new subdirectory on your machine.

`cp -r grachtenfestival newfeed`
`cd newfeed`

`rm -rf .git`

`remove the old ndtrc_model`
`rm -rf ndtrc_model`

clone it again in your project.

`git submodule add git@github.com:TheFeedFactory/ndtrc_model.git`

Edit cloudbuild.json to refer to the new project name (bottom of file)

Add a new cloudrun service: https://console.cloud.google.com/run?project=the-feedfactory

Create a new github repo
https://github.com/new

Create a new trigger
https://console.cloud.google.com/cloud-build/builds?project=the-feedfactory
