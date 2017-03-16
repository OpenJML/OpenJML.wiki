Find the revision you want to use: http://hg.openjdk.java.net/jdk8u/jdk8u-dev/langtools/rev/5bb4ad0363a7 (it’s jdk8u72-b04)

That tagged release matches the revision on the bundle you downloaded. I mirrored the jdk8u repo on GitHub, here: https://github.com/OpenJML/jdk8u-dev-langtools

On GitHub, the matching release is here: https://github.com/OpenJML/jdk8u-dev-langtools/releases/tag/jdk8u72-b04

To get things in order, you can execute the following commands:

```shell
git clone https://github.com/OpenJML/OpenJML.git
cd OpenJML
git checkout jdk8u
git subtree split --prefix OpenJDK/trunk/langtools
git subtree pull --prefix OpenJDK/trunk/langtools https://github.com/OpenJML/jdk8u-dev-langtools refs/tags/jdk8u72-b04
```
