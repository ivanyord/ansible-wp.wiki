Playbooks are one of Ansible's main parts. It's practically set of instructions that will be execution in order on your remote systems.

Example of playbook:

```--```

```- name: Manage plugins```

  ```hosts: all```

  ```serial: "100%"```

  ```remote_user: root```

  ```roles:```

    ```- manage_plugins```
