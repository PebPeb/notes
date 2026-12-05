# Gocryptfs

To get started you need a folder that is going to hold the encrypted files. In all the following instructions the folder `cipher` is going to be used. This folder can be called anything but it is where all the data is going to be stored for whatever files encrypted with it. After the folder is made we initiate it.

```
mkdir cipher
gocryptfs -init cipher
```

Lets say there is a folder `my_folder` I would like to encrypt. To do so I would run the following command. This command is used for the decryption and only the initial encryption. 

```
gocryptfs cipher my_folder
```

After running this command the folder will be unlocked. To lock it after use the following command.

```
 fusermount -u my_folder
```

