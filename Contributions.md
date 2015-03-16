# Table of content

* [Table of content](https://github.com/idrissneumann/vo-lifecycle/wiki/Contributions#table-of-content)
* [Maven deployment](https://github.com/idrissneumann/vo-lifecycle/wiki/Contributions#maven-deployment)

# Maven deployment

First of all, you need to be allowed to commit in the mvn-repo branch.

Then, you must build all available versions in your target directory.

Then, you must add or edit your .m2/settings.xml file as follows:

```xml
<!-- NOTE: MAKE SURE THAT settings.xml IS NOT READABLE BY OTHERS! -->
<settings>
    <servers>
        <server>
            <id>github</id>
            <username>{your github login}</username>
            <password>{your github password}</password>
        </server>
    </servers>
</settings>
```

Then, you can checkout the project and launch the following maven goals:

    mvn deploy