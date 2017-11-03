This is how I had to solve the issue of "CopyLibs" not found
1.  In NetBeans, Go to Tools-> Libraries.  Location should default to Global Libraries.
2.  Find the CopyLibs Task Library on the left.  Click on it and look at the Library Classpath of that .jar file.
3.  Select the Libraries location (top) of the github local repository.
4.  Add that .jar file to the Library Classpath of the CopyLibs Task