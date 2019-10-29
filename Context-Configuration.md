The following list details the minimum options that should be changed to your respective cluster's information and updated inside of the context configuration menu.

* **remote_user_name** -  Username on the cluster.

* **remote_exec_host** - Ssh host name, this should be a fully qualified host name or a host name that can be resolved by the system as your cluster host name. 

* **remote_project_archive** - Directory on the same remote server safe for archiving potentially large data files.

* **remote_project_work** - Directory the containing data files and all other project files. Should mirror the location chosen for remote installation.

* **remote_dependency** - This field should be equal to the value of remote_project_work followed by `derivatives/lossless/code/dependencies`.

*** 

[ :house: **Return to Main Page**](https://github.com/BUCANL/BIDS-Lossless-EEG/wiki)