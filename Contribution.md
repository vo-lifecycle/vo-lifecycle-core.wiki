# Maven deployment

Add or edit your .m2/settings.xml file as follow ::

    <!-- NOTE: MAKE SURE THAT settings.xml IS NOT WORLD READABLE! -->
    <settings>
        <servers>
            <server>
                <id>github</id>
                <username>{your github login}</username>
                <password>{your github password}</password>
            </server>
        </servers>
    </settings>

Then, you can checkout the project and launch the following maven goals ::

    mvn clean deploy