(Demodulated) Nashorn Engine
==============

Nashorn engine is an open source implementation of the
[ECMAScript Edition 5.1 Language Specification](https://es5.github.io).
It also implements many new features introduced in ECMAScript 6
including template strings; `let`, `const`, and block scope; iterators
and `for..of` loops; `Map`, `Set`, `WeakMap`, and `WeakSet` data types;
symbols; and binary and octal literals. It is written in Java and runs
on the Java Virtual Machine.

Nashorn used to be part of the JDK until Java 14. This project provides
a standalone version of Nashorn suitable for use with Java 11 and later.

Nashorn is free software, licensed under
[GPL v2 with the Classpath exception](https://github.com/openjdk/nashorn/blob/master/LICENSE),
just like the JDK.

**Demodulated** Nashorn Engine makes use of modules optional for people who don't use
Java's dumbest feature ever made (modules).

Importantly, modules support is not completely removed. It's just made optional.

Documentation
=============

[View the JavaDoc](https://www.javadoc.io/doc/org.openjdk.nashorn/nashorn-core).

Making Nashorn standalone is still a work in progress. There is no
standalone user's guides for it yet. The best current guides are
Nashorn-related documents last published by Oracle with Java 14:

  * [Nashorn User's Guide](https://docs.oracle.com/en/java/javase/14/nashorn/)
  * [Java Scripting Programmer's Guide](https://docs.oracle.com/en/java/javase/14/scripting/index.html)

(When browsing these guides, mentally substitute `org.openjdk.nashorn` in place of `jdk.scripting.nashorn` module name and `jdk.nashorn` package name.)


Getting Started
===============
Latest version of Nashorn is 15.7+d1, available from [Github Releases](https://github.com/5GameMaker/DemodulatedNashorn/releases/15.7). You can check the [change log](CHANGELOG.md) to see what's new. Relevant official release is available on [Maven Central](https://search.maven.org/artifact/org.openjdk.nashorn/nashorn-core/15.7/jar)

If you're using modules (why) you may want to include Nashorn and its dependencies in whatever way you're supposed to.

You also must add the following libraries as otherwise Nashorn will not work:
```groovy
def asmVersion = "7.3.1"

dependencies {
    implementation "org.ow2.asm:asm:$asmVersion"
    implementation "org.ow2.asm:asm-commons:$asmVersion"
    implementation "org.ow2.asm:asm-tree:$asmVersion"
    implementation "org.ow2.asm:asm-util:$asmVersion"
}
```

While standalone Nashorn is primarily meant to be used with Java 15 and later versions, it can also be used with Java versions 11 to 14 that have a built-in version of Nashorn too. See [this page](https://github.com/szegedi/nashorn/wiki/Using-Nashorn-with-different-Java-versions) for details on use when both versions are present.

Building From Source
====================
Nashorn uses Ant as its build system.
```
cd make/nashorn
ant jar
```
will download the dependencies and build the JAR file. Other notable targets are `test` for running its own internal test suite, or  `test262-parallel` for running the [official ECMA-262 test suite for ECMAScript 5.1](https://github.com/tc39/test262/tree/es5-tests). You will need to execute `ant get-test262` to download the tests into Nashorn's local test directory once.

Contributing
============

If you want to contribute to Nashorn please do so on the [OpenJDK Nashorn](https://github.com/openjdk/nashorn)'s
repository. I have no expertise to verify your contribution.

You may send your PR to this repository if you truly believe it belongs here, though keep in mind that if it's not
removing module support or uses AI it won't be accepted.

## Issue tracking

If you think you have found a bug in Nashorn, first make sure that you
are testing against the latest version - your issue may already have
been fixed. If not, search our
[issues list](https://bugs.openjdk.java.net/browse/JDK-8255842?jql=project%3DJDK%20AND%20component%3Dcore-libs%20AND%20Subcomponent%3Djdk.nashorn)
in the Java Bug System (JBS) in case a similar issue has already been
opened. More information on where and how to report a bug can be found
at [bugreport.java.com](https://bugreport.java.com/). Use component
"Core Libraries" and Subcomponent "jdk.nashorn" when filing an issue.

## Discussion

Discussion of Nashorn development happens on the
[nashorn-dev](https://mail.openjdk.java.net/mailman/listinfo/nashorn-dev)
mailing list.

## This whole project is a [2 line change](https://github.com/5GameMaker/DemodulatedNashorn/commit/a413c7a9c5599c31a16282579df6149bbbbabb67#diff-ae2082f00c778b6fe1a8d622f473bb74d7a4e5f659511171cdb7541f375d2e4a), why is this not a PR

The contribution requirements for OpenJDK require me to register with Oracle which I don't want to do. If you
are a known contributor, please consider reviewing and submitting this change on my behalf.