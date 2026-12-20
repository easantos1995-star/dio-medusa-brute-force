# 📝 Diário de Bordo — Laboratório Medusa & Kali Linux

Este arquivo registra em ordem cronológica cada etapa realizada, comandos, dúvidas, problemas encontrados e soluções aplicadas. Depois usamos este histórico para manter o `README.md` final sempre preciso e fiel ao que foi executado.

---

## 2026-12-20 — Início do Projeto
- Estrutura inicial do repositório criada.
- Estado atual do ambiente: **Oracle VirtualBox `7.2.8` instalado**, **Kali Linux `2026.1`** (`kali-linux-2026.1-virtualbox-amd64.vdi`) e **Metasploitable 2** adicionados no VirtualBox.
- Dificuldade encontrada e resolvida: na criação da VM no VirtualBox 7.2.8, o disco `Metasploitable.vmdk` não aparecia na lista suspensa de discos existentes; foi necessário adicioná-lo pelo seletor de disco (**Acrescentar / Add**).
- **Metasploitable 2 iniciado com sucesso!**
  - Interface `eth0` em rede *Host-Only*: IP **`192.168.56.101`**, máscara `255.255.255.0`, broadcast `192.168.56.255`, MAC `08:00:27:a3:42:2f`.
  - DVWA esperado em `http://192.168.56.101/dvwa/` (a validar).
- Conectividade validada: `ping 192.168.56.101` com `3 packets transmitted, 3 received, 0% packet loss` (`ttl=64`, `rtt avg = 0.905 ms`).
- **Reconhecimento inicial concluído (Nmap `7.98`):**
  - Comando: `nmap -sV -p 21,80,139,445 192.168.56.101` (`12.52s`)
  - `21/tcp` (`ftp`): `vsftpd 2.3.4`
  - `80/tcp` (`http`): `Apache httpd 2.2.8 ((Ubuntu) DAV/2)`
  - `139/tcp` e `445/tcp` (`netbios-ssn`): `Samba smbd 3.X - 4.X (workgroup: WORKGROUP)`
- **Consolidação do `README.md`:**
  - Integradas as seções de FTP, DVWA (incluindo transição `http` → `web-form` e análise HTTP `302`), SMB (enumeração com `enum4linux`, validação com `smbclient` e distinção de *password spraying*), resultados consolidados, mitigações (incluindo FTP), conclusão e considerações finais.
  - Correções aplicadas: IP padronizado de `192.168.56.102` para **`192.168.56.101`**, ortografia (`Força Bruta`, `password` / `qwerty`), descrição da flag `-T` do Medusa (total de hosts simultâneos) e tabelas convertidas para GitHub Flavored Markdown.
- Pendências rápidas para fechar a entrega:
  - Preencher IP do Kali Linux (`ip a`);
  - Preencher credencial validada no FTP;
  - Registrar se o teste específico de *password spraying* (senha única `-p`) e a nota do nível `high` do DVWA foram confirmados;
  - Salvar wordlists em `/wordlists` (concluído: `users.txt`, `pass.txt`, `smb_users.txt` e `senhas_spray.txt`);
  - *(Opcional)* Adicionar capturas de tela em `/images` — referências pendentes removidas do `README.md`;
  - Publicar repositório público no GitHub e enviar o link na DIO.
