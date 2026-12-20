Vector
=========

This role install vector on EL

Role Variables
--------------

|vars|description|
|------|------------|
|vector_version|The version of Vector to install|
|clickhouse_host|The hostname or IP address of the ClickHouse server|
|lighthouse_port|The port for Lighthouse|
|lighthouse_host|The hostname or IP address of the Lighthouse server|

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
         - { role: vector-role }

License
-------

MIT

Author Information
------------------

robotrainer
