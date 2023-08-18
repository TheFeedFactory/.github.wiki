I mostly create by copying an existing feed to a new subdirectory on your machine.

cp -r grachtenfestival newfeed
cd newfeed

rm -rf .git
# remove the old ndtrc_model
rm -rf ndtrc_model
# clone it again in your project.

git submodule add git@github.com:TheFeedFactory/ndtrc_model.git
