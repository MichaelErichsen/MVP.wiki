# How to build a Maven Tycho project

Main source: [Vogella: Eclipse Tycho for building plug-ins, OSGi bundles and Eclipse applications - Tutorial](https://www.vogella.com/tutorials/EclipseTycho/article.html)

# Root project

Create a general project in Eclipse to con tain all other projects and files.
Enable pomless Tycho builds by adding a `.mvn/extensions.xml` descriptor. 
See [Enable pomless Tycho build](https://www.vogella.com/tutorials/EclipseTycho/article.html#enable-pomless-tycho-build).
 
Create subfolders `bundles`, `features`, and `releng`.
Add a root Project Object Model file called `pom.xml`.
See [Create pom in the root project](https://www.vogella.com/tutorials/EclipseTycho/article.html#create-pom-in-the-root-project)

# Build configuration

Create a configuration folder in releng with a general project of the same name inside it.
Add a build configuration Project Object Model file called `pom.xml`.
See [Create pom for the build configuration](https://www.vogella.com/tutorials/EclipseTycho/article.html#create-pom-for-the-build-configuration)

# First test

Run `mvn clean verify` using `Run as` `Maven build`.

# Plug-in project

Create a folder and a plug-in project of the same name inside `bundles`.
Run the product file of the plug-in as `Java Application`.
Update the run configuration by adding required plug-ins and run again.

# Create bundles build configuration

Add a bundle Project Object Model file called `pom.xml` in `bundles`.
See [Add pom for bundles directory](https://www.vogella.com/tutorials/EclipseTycho/article.html#add-pom-for-bundles-directory)

Add a module statement in the root pom.xml for `bundles`.

# Second test

Run `mvn clean verify` again.