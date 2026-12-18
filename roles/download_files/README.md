# Ansible Role - radiorabe.common.download_files

Download files using [`ansible.builtin.get_url`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/get_url_module.html).

## Requirements

None

## Role Variables

| Variable | Default | Description |
| -------- | ------- | ----------- |
| `download_files_list` | `[]` | Files to download. Each item is passed to `ansible.builtin.get_url` and needs at least a `url`. Any other module argument (`dest`, `mode`, `checksum`, ...) may be set per item. Don't pass any unsafe input! |
| `download_files_destination` | `/tmp/` | Default destination path for items without `dest`. |
| `download_files_mode` | `"0644"` | Default file mode for items without `mode`. |
| `download_files_locally` | `false` | Download files to Ansible host (127.0.0.1) instead of remote host. |

## Dependencies

None

## Example Playbook

```yaml
- hosts: all
  roles:
    - role: radiorabe.common.download_files
      vars:
        download_files_list:
          - url: https://raw.githubusercontent.com/radiorabe/ansible-collection-common/main/LICENSE
          - url: https://raw.githubusercontent.com/radiorabe/ansible-collection-common/main/LICENSE
            dest: /tmp/LICENSE-copy
            mode: "0600"
        download_files_destination: /tmp/
        download_files_locally: false
```

## License

This role is free software: you can redistribute it and/or modify it under the terms of the GNU Affero General Public License as published by the Free Software Foundation, version 3 of the License.
