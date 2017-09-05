Nidan relies on some tools and libraries on your system.

**Web frontend** needs a working Apache2 with PHP and MySQL. To improve security, i suggest to implement SSL for Nidan virtual hosts.

* PHP 5.x or 7.x
* Apache 2.4.x
* MySQL 5.x or MariaDB 10.x

The **Agents**, written in Python, needs:

* NMap 6.x
* Python-nmap
* Python-schedule
* Python-jsonpickle
* Python-request

To install all required libraries and modules:

    sudo apt install nmap python-pip 
    sudo pip install python-nmap python-schedule python-jsonpickle request

Should be enought to run Nidan agents :-)