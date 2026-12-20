# 🧪 Desafio DIO: Simulando Ataques de Força Bruta com Kali Linux e Medusa

> [!IMPORTANT]
> **Aviso Ético e Legal:** Todo este projeto foi desenvolvido exclusivamente em **ambiente de laboratório isolado e controlado** (Oracle VirtualBox em rede interna *Host-Only*), utilizando máquinas e aplicações intencionalmente vulneráveis (**Metasploitable 2** e **DVWA**) para fins educacionais e de estudo em segurança defensiva. **Nunca** realize testes de autenticação, enumeração ou auditoria em sistemas sem autorização prévia e explícita.

---

## 📋 1. Sobre o Projeto

Projeto prático desenvolvido para o desafio da **Digital Innovation One (DIO)** com o objetivo de implementar, documentar e analisar cenários controlados envolvendo tentativas automatizadas de autenticação contra serviços vulneráveis (**FTP**, **formulário Web/DVWA** e **SMB**), destacando a validação manual dos resultados e as **medidas de mitigação e prevenção** aplicáveis a ambientes reais.

### 🎯 Objetivos de Aprendizagem
- Compreender ataques de força bruta e *password spraying* em diferentes serviços (FTP, Web e SMB);
- Utilizar o **Kali Linux** e o **Medusa** para auditoria de segurança em ambiente controlado;
- Documentar processos técnicos, hipóteses, dificuldades e validações de forma clara e estruturada;
- Reconhecer vulnerabilidades comuns e propor recomendações defensivas eficazes;
- Utilizar o GitHub como portfólio técnico para compartilhar documentação e evidências.

---

## 🗂️ Estrutura do Repositório

```text
.
├── README.md                 # Documentação principal do projeto
├── docs/
│   └── diario-de-bordo.md    # Registro cronológico da execução, ajustes e aprendizados
├── images/                   # Capturas de tela das etapas (evidências do laboratório)
├── scripts/                  # Scripts auxiliares criados durante o desafio
└── wordlists/                # Wordlists simples utilizadas no laboratório
```

---

## 🖥️ 2. Configuração do Ambiente

| Máquina / Componente | Papel | Sistema / Versão | Modo de Rede | Endereço / URL |
| :--- | :--- | :--- | :--- | :--- |
| **Hypervisor** | Virtualização | Oracle VirtualBox `7.2.8` | — | — |
| **Atacante** | Estação de auditoria | Kali Linux `2026.1` | Host-Only | *(confirmar via `ip a`)* |
| **Alvo** | Servidor vulnerável | Metasploitable 2 | Host-Only | `192.168.56.101` |
| **Aplicação Web** | Alvo HTTP (formulário) | DVWA (integrado ao Metasploitable 2) | Host-Only | `http://192.168.56.101/dvwa/login.php` |

> [!NOTE]
> **Padronização de IP:** Os exemplos textuais inicialmente citavam `192.168.56.102`, mas os registros reais obtidos via `ifconfig` e `nmap` no laboratório apontaram o Metasploitable 2 em **`192.168.56.101`**. Toda a documentação abaixo foi padronizada para `192.168.56.101`.

### 2.1 Verificação de Conectividade
- Interface `eth0` do Metasploitable 2: `192.168.56.101` (máscara `255.255.255.0`, broadcast `192.168.56.255`, MAC `08:00:27:a3:42:2f`).
- Teste de conectividade a partir do Kali Linux (`ping 192.168.56.101`):
  - Resultado: `3 packets transmitted, 3 received, 0% packet loss`, `ttl=64`, `rtt min/avg/max/mdev = 0.715/0.905/1.216/0.221 ms`.
- **Observação de montagem do ambiente:** na criação da VM no VirtualBox `7.2.8`, o disco `Metasploitable.vmdk` não aparecia na lista suspensa de discos existentes; foi necessário adicioná-lo manualmente pelo seletor de disco (**Acrescentar / Add**).

---

## 🔍 3. Reconhecimento Inicial (Nmap)

Foi realizada uma varredura de detecção de serviços e versões nas portas principais do desafio utilizando o **Nmap `7.98`**:

```bash
nmap -sV -p 21,80,139,445 192.168.56.101
```

**Saída resumida** (`Host is up`, latência `0.0013s`, tempo total `12.52s`, `Service Info: OS: Unix`):

| Porta / Protocolo | Estado | Serviço | Versão Identificada |
| :--- | :--- | :--- | :--- |
| `21/tcp` | `open` | `ftp` | `vsftpd 2.3.4` |
| `80/tcp` | `open` | `http` | `Apache httpd 2.2.8 ((Ubuntu) DAV/2)` |
| `139/tcp` | `open` | `netbios-ssn` | `Samba smbd 3.X - 4.X (workgroup: WORKGROUP)` |
| `445/tcp` | `open` | `netbios-ssn` | `Samba smbd 3.X - 4.X (workgroup: WORKGROUP)` |

---

## ⚔️ 4. Teste de Força Bruta no FTP

### 4.1 Objetivo
Avaliar a resistência do serviço FTP do Metasploitable 2 (`192.168.56.101`, porta `21`) contra tentativas automatizadas de autenticação com uma lista simples de usuários e senhas.

### 4.2 Wordlists utilizadas
Foram definidas listas reduzidas para fins didáticos, disponíveis em [`/wordlists`](./wordlists):

- [`users.txt`](./wordlists/users.txt): `user`, `msfadmin`, `admin`, `root`
- [`pass.txt`](./wordlists/pass.txt): `123456`, `password`, `qwerty`, `msfadmin`, `654321` *(corrigido erro de digitação do rascunho original: `passwordznqwerty` → `password` e `qwerty` em linhas separadas)*

### 4.3 Execução e parâmetros do Medusa
O teste foi realizado com o módulo **FTP** do Medusa apontando para o alvo `192.168.56.101`.

| Parâmetro | Função |
| :--- | :--- |
| `-h` | Define o endereço IP do alvo (`192.168.56.101`) |
| `-U` | Define o arquivo com a lista de usuários (`users.txt`) |
| `-P` | Define o arquivo com a lista de senhas (`pass.txt`) |
| `-M ftp` | Seleciona o módulo de autenticação FTP |
| `-t 6` | Define o número de tarefas (threads) simultâneas |

*(Registre aqui o comando exato utilizado no seu terminal e a saída do Medusa.)*

### 4.4 Validação manual
Após o retorno da ferramenta, a autenticação foi confirmada manualmente com o cliente FTP padrão (`ftp 192.168.56.101`), assegurando que o serviço realmente aceitou as credenciais reportadas.

- **Credencial validada:** *(preencher com o par usuário:senha confirmado no lab)*

### 4.5 Análise
O cenário demonstrou como credenciais fracas ou previsíveis comprometem rapidamente um serviço de rede quando não existem mecanismos de proteção contra tentativas repetidas. Além disso, o serviço identificado (`vsftpd 2.3.4`) é legado e trafega credenciais em texto claro.

---

## 🌐 5. Teste de Força Bruta no DVWA (Formulário Web)

### 5.1 Objetivo
Executar um teste controlado contra o formulário de autenticação do **DVWA** hospedado em:

```text
http://192.168.56.101/dvwa/login.php
```

### 5.2 Análise do formulário
Durante a inspeção da página de login foram identificados:
- **Campos do formulário:** `username`, `password` e `Login`;
- **Método HTTP:** `POST`;
- **Indicador de falha:** mensagem `Login failed` exibida em tentativas inválidas.

### 5.3 Adaptação entre módulos do Medusa (`http` → `web-form`)
Na primeira tentativa foi testado o módulo `http`, porém a versão do Medusa instalada no laboratório não apresentou as opções esperadas para autenticação por formulário HTML.

Após consultar os parâmetros suportados pelos módulos (`medusa -M http -q` e `medusa -M web-form -q`), o teste foi adaptado para o módulo **`web-form`**, que oferece opções específicas para formulários:
- `FORM` — caminho da página de login (`/dvwa/login.php`);
- `FORM-DATA` — estrutura de envio do formulário;
- `DENY-SIGNAL` — string usada para identificar falha de autenticação (`Login failed`);
- `CUSTOM-HEADER` e `USER-AGENT` — cabeçalhos HTTP personalizados.

> [!NOTE]
> Revise no seu registro local a capitalização exata do botão (`Login=Login` vs `Login=login`) e os placeholders utilizados no campo `FORM-DATA`, garantindo que reflitam exatamente o que funcionou no seu terminal.

### 5.4 Comportamento HTTP `302` e falsos positivos
Durante os testes, foi observado o código de resposta HTTP **`302` (redirecionamento)**. Esse comportamento exigiu atenção especial na interpretação do resultado:
- O redirecionamento após autenticação influencia a forma como a ferramenta classifica cada tentativa;
- Textos como `admin` e `password` **não** devem ser usados isoladamente como indicador de sucesso, pois o próprio DVWA apresenta dicas contendo essas palavras na interface;
- A confirmação precisa depende sempre da validação manual do acesso real.

### 5.5 Validação da autenticação
A credencial identificada (`admin:password`) foi validada manualmente pelo navegador. Após o login, a aplicação exibiu informações da área autenticada:

```text
Username: admin
Security Level: high
PHPIDS: disabled
```

> [!TIP]
> **Nota técnica:** O nível de segurança `high` do DVWA adiciona proteções extras contra automação em formulários internos (como atraso de resposta e tokens anti-CSRF). Vale registrar em sua anotação se o nível `high` já estava ativo durante o teste da página de login principal ou se foi exibido na área de configuração após o acesso.

### 5.6 Análise
O cenário reforçou que **a análise do comportamento HTTP da aplicação e a validação manual são indispensáveis**: confiar cegamente em mensagens automáticas de uma ferramenta pode gerar falsos positivos.

---

## 📁 6. Enumeração de Usuários e Testes SMB

### 6.1 Objetivo
Avaliar o serviço SMB do Metasploitable 2 (`192.168.56.101`, portas `139` e `445`), seguindo o fluxo:
1. Enumeração de usuários e compartilhamentos;
2. Construção de listas reduzidas para teste controlado;
3. Execução de testes automatizados com Medusa (módulo `smbnt`);
4. Distinção e validação do conceito de *password spraying*;
5. Validação manual do acesso aos compartilhamentos SMB.

### 6.2 Enumeração de usuários
Utilizou-se a ferramenta **`enum4linux`** contra `192.168.56.101` (com saída salva em `enum4_output.txt`). A enumeração retornou contas de sistema e usuários do ambiente, incluindo:
- `msfadmin`
- `service`

### 6.3 Listas utilizadas
- [`smb_users.txt`](./wordlists/smb_users.txt): `user`, `msfadmin`, `service`
- [`senhas_spray.txt`](./wordlists/senhas_spray.txt): `password`, `123456`, `welcome123`, `msfadmin`

### 6.4 Teste automatizado com Medusa (`smbnt`)
O módulo **`smbnt`** do Medusa foi utilizado com as listas criadas.

| Parâmetro | Função |
| :--- | :--- |
| `-h` | Define o endereço IP do alvo (`192.168.56.101`) |
| `-U` | Define o arquivo com a lista de usuários (`smb_users.txt`) |
| `-P` | Define o arquivo com a lista de senhas (`senhas_spray.txt`) |
| `-M smbnt` | Seleciona o módulo SMBNT |
| `-t 2` | Define o número de tarefas (threads) simultâneas por host |
| `-T 50` | Define o total máximo de **hosts** testados simultaneamente *(corrigido: não representa o limite de tentativas do módulo)* |

Resultado registrado no laboratório:

```text
User: msfadmin
Password: msfadmin
SUCCESS
```

### 6.5 Validação do acesso SMB
A credencial foi confirmada manualmente com `smbclient` apontando para `//192.168.56.101` com o usuário `msfadmin`, que retornou os seguintes compartilhamentos disponíveis:

```text
ADMIN$
msfadmin
IPC$
print$
tmp
opt
```

### 6.6 Distinção: Força Bruta vs. *Password Spraying*
Enquanto a força bruta tradicional testa várias senhas contra uma única conta (ou um conjunto de listas `-U` e `-P`), o **password spraying** testa **uma única senha comum** contra **múltiplos usuários** de cada vez, reduzindo a chance de acionar bloqueios individuais de conta.

> **Status do registro:** o teste inicial com `-P senhas_spray.txt` avaliou múltiplas senhas contra múltiplos usuários. Para caracterizar estritamente o cenário de *password spraying*, conclua e registre também a evidência usando uma única senha fixa (opção `-p`) contra a lista `smb_users.txt`.

---

## 📊 7. Consolidação dos Resultados Obtidos

| Serviço | Técnica / Etapa | Resultado | Status |
| :--- | :--- | :--- | :--- |
| **Rede / Host** | Descoberta e Nmap (`7.98`) | Portas `21`, `80`, `139` e `445` abertas em `192.168.56.101` | ✅ Concluído |
| **FTP** (`vsftpd 2.3.4`) | Teste automatizado + validação | Credencial válida identificada e confirmada manualmente *(preencher par)* | 🟡 Detalhar credencial |
| **Web / DVWA** (`Apache 2.2.8`) | Teste em formulário (`web-form`) + validação | `admin:password` identificado e confirmado no navegador | ✅ Concluído |
| **SMB** (`Samba 3.X - 4.X`) | Enumeração (`enum4linux`) | Usuários (`msfadmin`, `service`) e compartilhamentos identificados | ✅ Concluído |
| **SMB** (`Samba 3.X - 4.X`) | Teste automatizado (`smbnt`) + validação | `msfadmin:msfadmin` validado via `smbclient` | ✅ Concluído |
| **SMB** (`Samba 3.X - 4.X`) | *Password spraying* (senha única `-p`) | Registro específico com senha única contra múltiplos usuários | 🟡 Pendente confirmar |

---

## 🛡️ 8. Medidas de Mitigação e Prevenção

### 8.1 Proteção geral contra força bruta e *password spraying*
- Utilizar senhas fortes, longas e únicas (evitar credenciais padrão ou previsíveis);
- Implementar limitação de taxa (*rate limiting*) e bloqueio temporário/progressivo após falhas consecutivas;
- Habilitar **autenticação multifator (MFA)** sempre que disponível;
- Monitorar e correlacionar logs de autenticação em ferramentas de detecção/SIEM para identificar padrões anormais (inclusive poucas falhas distribuídas em várias contas, típicas de *password spraying*);
- Manter sistemas operacionais e serviços constantemente atualizados.

### 8.2 Proteção do serviço FTP
- Substituir FTP em texto claro por protocolos criptografados (**SFTP** ou **FTPS**);
- Atualizar ou substituir versões legadas e vulneráveis (como `vsftpd 2.3.4`);
- Desabilitar login anônimo e contas não utilizadas;
- Restringir o acesso à porta `21` por firewall apenas a origens confiáveis;
- Aplicar bloqueio automático contra tentativas repetidas (ex.: `Fail2ban`).

### 8.3 Proteção de aplicações web (ex.: DVWA)
- Aplicar *rate limiting* e bloqueio temporário por conta/IP após múltiplas falhas;
- Utilizar **CAPTCHA** após tentativas inválidas consecutivas e tokens **anti-CSRF** em formulários;
- Implementar **MFA** e armazenar senhas com funções de hash seguras (Argon2 ou bcrypt);
- Exibir mensagens de erro genéricas que não revelem se o usuário existe ou dicas de credenciais;
- Registrar tentativas de login e monitorar redirecionamentos/respostas anômalas (como códigos `302` inesperados).

### 8.4 Proteção do serviço SMB
- Desativar o protocolo legado **SMBv1** e utilizar apenas versões seguras (SMBv2/v3 com assinatura e criptografia);
- Restringir enumeração anônima/nula de usuários e compartilhamentos;
- Eliminar senhas padrão e desabilitar contas desnecessárias;
- Aplicar o **princípio do menor privilégio** nas permissões de compartilhamentos;
- Restringir o acesso às portas `139` e `445` por firewall e nunca expor o SMB diretamente a redes não confiáveis;
- Monitorar eventos de autenticação e acesso a compartilhamentos.

---

## ✅ 9. Conclusão e Considerações Finais

### Conclusão
A prática permitiu compreender, na prática e em ambiente totalmente controlado, como serviços com **credenciais fracas, versões legadas e ausência de controles defensivos** se tornam vulneráveis a tentativas automatizadas de autenticação. A realização do ciclo completo — preparação do ambiente isolado, reconhecimento com Nmap, análise dos serviços FTP, Web (DVWA) e SMB, validação manual e definição de mitigações — demonstrou que o risco não está apenas na existência de ferramentas de auditoria, mas principalmente na combinação de **más configurações, exposição desnecessária e falta de monitoramento**.

### Considerações Finais e Lições Aprendidas
- **A validação manual é obrigatória:** comportamentos como redirecionamentos HTTP (`302`) e textos de dica no DVWA mostram que saídas automatizadas precisam ser confirmadas manualmente para evitar falsos positivos.
- **Diferença entre técnicas importa na defesa:** *password spraying* foi desenhado justamente para escapar de bloqueios simples por conta; por isso, políticas de senha fortes, MFA e monitoramento centralizado de logs são essenciais em conjunto.
- **Adaptação faz parte do dia a dia:** diferenças entre versões de ferramentas (como módulos `http` vs. `web-form` no Medusa) e particularidades do ambiente (como a adição manual do disco `.vmdk` no VirtualBox `7.2.8`) exigem consulta à documentação oficial e pensamento analítico.
- **Ética acima de tudo:** todo o conhecimento adquirido aqui tem como foco **avaliar riscos com autorização e fortalecer defesas**, nunca explorar sistemas sem permissão.

---

## 📚 10. Referências e Recursos Úteis
- [Slide DIO — Criando um Ataque Brute Force de senhas com Medusa e Kali Linux](https://hermes.dio.me/files/assets/2dd3d3ad-b7e5-4325-8d1d-ddd8e7205fea.pdf)
- [Kali Linux – Site Oficial](https://www.kali.org/)
- [DVWA – Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Medusa – Documentação Oficial](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap – Manual Oficial](https://nmap.org/book/)
- [GitHub Quick Start (DIO)](https://github.com/digitalinnovationone/github-quickstart)
- [GitBook: Formação GitHub Certification](https://aline-antunes.gitbook.io/formacao-fundamentos-github)
- [Documentação do GitHub](https://docs.github.com/)
- [Guia de Sintaxe Markdown no GitHub](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

---

## 📋 Checklist de Entrega na DIO
- [ ] Assistir a todas as vídeo-aulas da DIO
- [x] Configurar ambiente (VirtualBox `7.2.8` + Kali Linux `2026.1` + Metasploitable 2 + rede Host-Only)
- [x] Executar reconhecimento inicial com Nmap (`7.98`)
- [x] Documentar cenário 1: FTP (revisar credencial validada e wordlists em `/wordlists`)
- [x] Documentar cenário 2: Formulário Web / DVWA (revisar nota do nível `high`)
- [x] Documentar cenário 3: Enumeração e testes SMB (confirmar registro específico de *password spraying*)
- [x] Definir medidas de mitigação, conclusão e considerações finais
- [ ] *(Opcional)* Adicionar capturas de tela em `/images` e referenciá-las no `README.md`
- [ ] Confirmar IP do Kali Linux (`ip a`) na tabela de ambiente
- [ ] Publicar repositório público no GitHub e enviar o link na plataforma da DIO
