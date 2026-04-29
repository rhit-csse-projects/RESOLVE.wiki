We all love jars. However, the kind of jar that this wiki is about is relating to the executable file that can run the verifying compiler. Here are the simple steps to create a jar, and then run the jar file.

* **Step 1: Create the jar.**

At the root level of your directory, run: 
`mvn package -Dmaven.test.skip=true`

You'll want to make sure that you have maven installed so that you can run this command. You unfortunately need `-Dmaven.test.skip=true` because there are some tests that fail because they depend on... you guessed it, a jar file to be created! 

After you run the command, you should see a brand new jar inside your /target folder

<img width="396" height="556" alt="Screenshot 2026-04-29 at 11 45 44 AM" src="https://github.com/user-attachments/assets/ce310ee2-bf81-4711-a0b3-05fe51659f16" />

For fun, you can even create a shell script configuration if you are so inclined: 
<img width="821" height="530" alt="Screenshot 2026-04-29 at 11 53 38 AM" src="https://github.com/user-attachments/assets/94aaa53f-10a4-41ef-b9a2-5b973af28253" />


* **Step 2: Run the jar.**

If you are using intelliJ, I reccomend setting up a brand new configuration file, as seen below.

<img width="1654" height="1064" alt="Screenshot 2026-04-29 at 11 46 52 AM" src="https://github.com/user-attachments/assets/f69bc8c7-a1b9-45c6-82da-02758a08dda0" />

The key notes here are: 
* Make sure you create a jar application configuration file
* Add the jar file path
* Make sure your working directory is RESOLVE-Workspace/Main/Concepts/Stack_Template (or whatever template you end up choosing)
* Add the arguments you want (for me, that's -sprove, -addConstraints and the realization file Obvious_Flipping_Realiz.rb)

Once you create this configuration, you can run the jar on any working realization file.

** Note **

If you want to change the version number, simply update the version tag in the pom. 
