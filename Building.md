Minion is built into an executable `.jar` using maven. Any changes to the code will require a new build which must be transferred to the AWS EC2 instance via any common file transfer protocol (FTP). If you're using a GUI based terminal to connect to the EC2 instance, such as MobaXTerm, then you can simply just drag and drop the `.jar` file in. 

For simplicity I use `ssh` and `scp` to remotely login and transfer files.

## Installing Maven 
Before you can build the package you will need to have Maven installed. This can be done with the following commands.
```bash
sudo apt-get install mvn
# If the above did not successfully install try
sudo apt-get install maven
```

It is recommended that you validate whether Maven was installed. Use the following commands.
```bash
mvn
# Or for more details
mvn -version
```

## Building Minion
Building into a `.jar` can be done using the following command.
```bash
# In the root directory of the project
mvn package
```
This will build two `.jar` files in the `target/` directory. As a standalone, Minion requires the `.jar` with dependencies.

If all goes to plan you have successfully built the project. Next is to rename the `Minion-x.x-with-dependencies.jar` file to just `Minion.jar` and transfer it to the EC2 cloud. You will need to re-run the `.jar` inside of the instance with the new build.