# Overview

VO LifeCycle is a value object lifecycle framework. This framework can be used to manage all value object's state's transitions and validations in a single configuration file.

This framework can also be used to save value object changes with the following information:
* LifeCycle id
* Transition id
* Value object id
* Value object type
* Date of change
* State in (state before transition)
* State out (state after transition)

Finally this framework can also be used to save other events with the following information:
* Actor which is responsible of this event
* Date of event
* Value object (which is affected by the event) id
* Value object (which is affected by the event) type
* Type of event (failure, ...)
* Custom message

# JDK Version

JDK 1.7 and more

# Maven repository

    <repository>
        <id>vo-lifecycle-mvn-repo</id>
        <url>https://raw.github.com/idrissneumann/vo-lifecycle/mvn-repo/</url>
        <snapshots>
            <enabled>true</enabled>
            <updatePolicy>always</updatePolicy>
        </snapshots>
    </repository>

# Maven dependency

    <dependency>
        <groupId>vo-lifecycle</groupId>
        <artifactId>vo-lifecycle-core</artifactId>
        <version>${vo-lifecycle.version}</version>
    </dependency>

# Spring integration sample

_In progress_