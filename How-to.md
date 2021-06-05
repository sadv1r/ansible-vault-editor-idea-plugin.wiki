# [File vault](https://docs.ansible.com/ansible/latest/user_guide/vault.html#encrypting-files-with-ansible-vault)
## Encrypt opened file
1. Press `Tools` -> `Encrypt file as Ansible Vault`
2. Provide encryption password and press `OK` or `Enter`

## Create new encrypted file
1. Create file [as you regularly do](https://www.jetbrains.com/help/webstorm/populating-projects.html)
2. Press `Tools` -> `Open Ansible Vault Editor`
3. Provide encryption password and press `OK` or `Enter`
4. Type or paste needed text, key or whatever
5. Press `Encrypt and Replace`

## Modify existing Vault value
1. Put cursor on vault
2. Run [intention action](https://www.jetbrains.com/help/idea/intention-actions.html#apply-intention-actions) `Modify Vault` (Click the bulb icon (or press `Alt` + `Enter`) and select an action from the list)
3. Provide encryption password and press `OK` or `Enter`
4. Modify vault data
5. Press `Encrypt and Replace`

## Change vault password
1. Put cursor on vault
2. Run [intention action](https://www.jetbrains.com/help/idea/intention-actions.html#apply-intention-actions) `Change vault password` (Click the bulb icon (or press `Alt` + `Enter`) and select an action from the list)
3. Provide old encryption password and new password two times and press `OK` or `Enter`

# [YAML property vault](https://docs.ansible.com/ansible/latest/user_guide/vault.html#encrypting-individual-variables-with-ansible-vault)
## Encrypt YAML property
1. Put cursor on property value
2. Run [intention action](https://www.jetbrains.com/help/idea/intention-actions.html#apply-intention-actions) `Encrypt as Ansible Vault` (Click the bulb icon (or press `Alt` + `Enter`) and select an action from the list)
3. Provide encryption password and press `OK` or `Enter`

## Modify existing YAML property vault
1. Put cursor on vault
2. Run [intention action](https://www.jetbrains.com/help/idea/intention-actions.html#apply-intention-actions) `Modify vault value` (Click the bulb icon (or press `Alt` + `Enter`) and select an action from the list)
3. Provide encryption password and press `OK` or `Enter`
4. Modify vault property data
5. Press `Encrypt and Replace`

## Change YAML property vault password
1. Put cursor on property vault
2. Run [intention action](https://www.jetbrains.com/help/idea/intention-actions.html#apply-intention-actions) `Change vault value password` (Click the bulb icon (or press `Alt` + `Enter`) and select an action from the list)
3. Provide old encryption password and new password two times and press `OK` or `Enter`

# Any vault
## How to add [Vault ID label](https://docs.ansible.com/ansible/2.8/user_guide/vault.html#labelling-vaults)
1. Change Vault version to 1.2 (if not)
2. Add vault id label 