# Updating to a new release of OpenJDK

Java, and OpenJDK as its official reference implementation, continually evolve.
OpenJML is built as a revision of OpenJDK, so as OpenJDK evolves, those changes must be merged into OpenJML.
This page describes the process to do so.

As of this writing, OpenJML is consistent with OpenJDK 17 GA

## Find the OpenJDK source

The OpenJDK source is in a Github repository. You should upgrade to a specific tag in that release, say *$T* (e.g. jdk-17-ga).
Create a new, clean folder into which to clone the OpenJDK source, say *$JDK*. This folder must *not* be in any current GitHub repository.

```
mkdir -p $JDK
cd $JDK
git clone -b $T https://github.com/openjdk/jdk.git
```

## Make a new branch in your repo

Now go to your OpenJML repo at say, *$OJ*/OpenJML (which contains OpenJDKModule, OpenJMLTest etc.)
and make a new branch for doing this merge. Here *$OJ* is the folder into which you cloned the OpenJML and other repos
during the [development environment setup process](OpenJML-Development-Environment-Setup).

In fact, to be extra careful, I typically make a *brand-new* OpenJML repo following the [instructions](OpenJML-Development-Environment-Setup), separate from other development work. If something goes badly wrong, I can simply delete the working repo without affecting
any other ongoing work. Also, it can take some time to resolve all the conflicts that come with merging an OpenJDK update; by using
a separate repository, the effort can be intermingled with ongoing development.
```
cd $OJ/OpenJML
git checkout -b openjdk-src
```

## Copy the new source into the new branch
The goal of this step is to make a copy of the source and build files from the OpenJDK repo in the OpenJDKModule subfolder of the OpenJML repo, *on this branch*, so that it can later be merged into the actual development-module branch for OpenJML.
You have to be careful about this recursive copy, as you do not want to disturb the .git folder of your current repo.
```
cp -pR $JDK/jdk/* $OJ/OpenJML/OpenJDKModule/
```
This copy still leaves files within the current repo that need to be deleted. You can do this by hand or you can use the script
`$OJ/copy-jdk`. But caution: this deletes files, which is why doing this whole operation in a clean, bespoke clone is a good precaution.

If all looks well on manual inspection, then commit the result and push it to origin for safe-keeping and future use:
```
git add -A
git commit -m "Committing changes from tag $T"
git push
```

# Merging into the current development
This step merges the changes in OpenJDK with all of the changes that make OpenJML out of OpenJDK. Pick a new branch name to use for this merge. say *$B*.
```
git checkout development-module
git checkout -b $B
git merge openjdk-src > merge log
```
This merge step generally produces lots of conflicts; accordingly the output of the merge command is captured in a log file.
It is a lot of manual effort to inspect the changes, resolve the conflict and 
commit the result. As usual for conflicts: edit the conflicted file, stage it (`git add $file`), and, when all conflicts are resolved, commit the result (`git commit -m "Resolving conflicts for merge of OpenJDK $T"`)

# Build and Test the result

Now build and test the result of this merge, in the usual manner for OpenJML development. This may trigger debugging.
When all problems are fixed and committed on *$B*, then the changes can be merged back into the development stream.

If you have made other changes to the development-module branch in the meantime, you should merge those back into the *$B* branch,
and continue building, testing, and debugging. If you are working in a separate repo from your other OpenJML development, you will
want to push the state of the development-module branch to origin in that repo and then p[ull those changes into this special merge
repo.
```
In the main repo:
git push development-module

In this temporary repo:
git checkout development-module
git pull
git checkout $B
git merge development-module
```
Once *$B* is up to date with `development-module` (or if it already is), then all the OpenJDK changes can be merged back into `development-module`:
```
git checkout development-module
git merge $B
```

## Clean up and continue working

You can now continue working on OpenJML, with any new features of *$T* now available in OpenJML. You may need to upgrade the version of Java you are using for the bootstrap compiler. You can also now delete the temporary repo that was used for this merge, **but only after you have pushed the `openjdk-src` branch to the origin remote on GitHub**. You can also delete the clone of OpenJDK you made at *$JDK*.

