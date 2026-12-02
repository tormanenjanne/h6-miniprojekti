# h6-miniprojekti

Jellyfin media serveri

Asentaa palomuurin avaa portit 80,443,22

Luo uuden ansible käyttäjän **anatude**

Asentaa reverse proxyn, joka ohjaa kaikki liikenteet **jellyfin.h6-miniprojekti.store** porttiin 8096

Asentaa jellyfinin ja luo kansiot musiikille, elokuville ja sarjoille kaikki löytyy **/srv/media** alta

Jos haluat käyttää omassa koneessa muuta vastaamaan omia tietojasi:

- **site.yml** tiedostosta `domain: jellyfin.h6-miniprojekti.store`
- **hosts.ini** tiedostosta `212.147.249.27 ansible_user=root`
- **roles/users/tasks/main.yml** tiedostosta 
```
- name: ssh avain eetu
  ansible.builtin.authorized_key:
    user: "anatude"
    key: "sk-ssh-ed25519@openssh.com AAAAGnNrLXNzaC1lZDI1NTE5QG9wZW5zc2guY29tAAAAIMDOOMqVLBTQIRJ56Ek4PLCLrp9w8M5Sc6Qkom3+3QWhAAAABHNzaDo= wizard-yubikey"

- name: ssh avain janne
  ansible.builtin.authorized_key:
    user: "anatude"
    key: "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAILDdtyj6j3M9Dqx9coPPX9tBs/YjovGt45zf/zFocY8w miniprojekti@miniprojekti-virtualbox"
```

Ja noin sinulla on täysin toimiva media serveri

Tarkemmat ohjeet löytyy ![Ohjeet](https://github.com/tormanenjanne/h6-miniprojekti/blob/main/h6-miniprojekti.md)
