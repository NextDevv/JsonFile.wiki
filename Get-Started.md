# Import JsonFile to your project

Import the JitPack repository and the JsonFile dependency to your Gradle or Maven project

### MAVEN

#### Repository 
```XML
<repositories>
   <repository>
      <id>jitpack.io</id>
      <url>https://jitpack.io</url>
   </repository>
</repositories>
```

#### Dependency 
```XML
<dependency>
      <groupId>com.github.SpreestDev</groupId>
      <artifactId>JsonFile</artifactId>
      <version>V1.4.4</version>
</dependency>
```

### GRADLE
#### Repository 
```GRADLE
allprojects {
   repositories {
      maven { url 'https://jitpack.io' }
   }
}
```
#### Dependency 
```GRADLE
dependencies {
   implementation 'com.github.SpreestDev:JsonFile:V1.4.4'
}
```

# Create a file

To begin we're going to create a new Json File:

For java:

```JAVA 
JsonFile file = new JsonFile("parent directory", "file name")
```

For Kotlin:

```KOTLIN
val file = JsonFile("parent directory", "file name")
```

The "parent directory" is the path of the file or folder that you want to create or get your file

Then check if the file exists, if it doesn't exists create one
For kotlin:
```KOTLIN
    if(!file.exists())
        file.create()
```

For java:
```JAVA
    if(!file.exists())
        file.create()
```