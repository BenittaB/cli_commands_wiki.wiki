# Introduction
In Unix operating systems, the **chmod** command is used to change the access mode of a file. The name is an abbreviation of change mode. Which states that every file and directory has a set of permissions that control the permissions like who can read, write or execute the file. In this the permissions have three categories: read, write, and execute simultaneously represented by `r`, `w` and `x`. These letters combine together to form a specific permission for a group of users.

The `chmod` command is used to modify this permission so that it can grant or restrict access to directories and files. Let’s have a look at the syntax and options for the `chmod` command in Linux Operating System.

# Syntax
`chmod [options] [mode] [File_name] `


# Options

| Option        | Description   |
| ------------- | ------------- |
| **-R** | Apply the permission change recursively to all the files and directories within the specified directory.
| **-v** | It will display a message for each file that is processed. while indicating the permission change that was made.
| **-c** | It works same as `-v` but in this case it only displays messages for files whose permission is changed.
| **-f** | It helps in avoiding display of error messages.
| **-h** | Change the permissions of symbolic links instead of the files they point to.


# Frequently Asked Questions in “chmod” in Linux.
## 1) How do I view the current permissions of a file or directory?
```
ls -l
```

## 2) To see all the permissions that a particular directory or file has.
`ls -l example`


## 3) What are the different types of permissions in Linux, and what do they mean?
There are three types of permissions in Linux: 

* read (`r`)
* write (`w`)
* execute (`x`)

They are applied to:

* owner (`u`)
* group (`g`)
* other (`o`)

### 4) What is “chmod 777 “, “chmod 755” and “chmod +x “or “chmod a+x”?
`Chmod 777 [file_name]`

This command gives all three permissions to everyone (owner, group and other)

`chmod a+x [file_name]`

It makes a file executable for everyone. It is the most used command after we install an executable file, we still need to add a permission to actually make it an executable file.

`chmod 755 [file_name]`

In this case the owner can write, read and execute a file, group and other can only read and execute a file.

## 5) How can we revert changes made by “chmod” command in Linux?
To undo or revert changes made by “chmod” command in Linux , we can use the `chmod` command again but this time we should mention the correct permission we want. 

Here are the steps to undo or revert changes:

* Determine the correct permission you want and use `chmod` command again. 
> **For Example:** If we want to revert the changes to “rw-r–r–” (read and write permission for owner, read-only permission for group and others), according to this our octal value would be “644” (read = 4, write=2).
* Now open the directory and write the given command:
`chmod 644 [file_or_directory_name]`
>Here instead of “[file_or_directory_name]” use your file or directory name.


# Conclusion
The `chmod` command in Linux is used to modify the permissions and access mode of files and directories. These are the permissions that control who can read, write and execute the file. We have discussed two types of modes for specifying permission: symbolic and octal mode. In symbolic mode, one uses letters and operators to specify the permission. Whereas octal has a three-digit number for specifying the permission. The `chmod` command also provides some options for bulk modifications, for example: `-R` for recursive and `-v` and `-c` for displaying message. The overall conclusion is that `chmod` command in Linux is a very essential tool for managing file and directories permissions.