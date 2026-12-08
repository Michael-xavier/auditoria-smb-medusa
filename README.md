# Análise de Segurança SMB com Medusa

## Sobre o projeto

Este projeto foi feito como parte de um desafio prático da DIO. A ideia foi aprender, na prática, como verificar o serviço SMB, descobrir compartilhamentos e usuários e testar algumas combinações de usuário e senha em um laboratório controlado.

Usei o Kali Linux e o Metasploitable 2 em máquinas virtuais no VirtualBox. Como ainda estou aprendendo cibersegurança, este exercício também serviu para conhecer melhor algumas ferramentas usadas em uma análise básica.

## Ambiente utilizado

- Kali Linux: máquina usada para executar os testes.
- Metasploitable 2: máquina de laboratório usada como alvo.
- VirtualBox: programa usado para executar as máquinas virtuais.
- Nmap: identificação de portas e serviços.
- Enum4linux: enumeração de informações do SMB.
- Medusa: teste de combinações de usuários e senhas.
- SMBClient: teste de autenticação e acesso aos compartilhamentos.

**IP do alvo:** `192.168.56.102`

> Todos os testes foram realizados no ambiente virtual de laboratório, com máquinas próprias e isoladas.

## Etapas realizadas

### 1. Verificação das portas SMB

Executei o Nmap para verificar as portas 139 e 445:

```bash
nmap -sV -p 139,445 192.168.56.102
```

As duas portas apareceram abertas e o resultado identificou o serviço Samba no alvo.

### 2. Enumeração de compartilhamentos

Usei o SMBClient para listar os compartilhamentos sem informar usuário e senha:

```bash
smbclient -L //192.168.56.102 -N
```

O servidor permitiu a sessão anônima e mostrou compartilhamentos como `print$`, `tmp`, `opt`, `IPC$` e `ADMIN$`.

Também testei o acesso anônimo ao compartilhamento `tmp`:

```bash
smbclient //192.168.56.102/tmp -N
```

Consegui entrar e listar o conteúdo desse compartilhamento.

### 3. Enumeração de usuários

Usei o Enum4linux:

```bash
enum4linux -U 192.168.56.102
```

O comando retornou informações sobre usuários existentes no servidor. Com essas informações, montei uma pequena lista de nomes para usar no teste seguinte.

### 4. Preparação das listas

Criei dois arquivos:

- `users.txt`: contém os nomes de usuário testados.
- `passwords.txt`: contém as senhas de teste.

As listas são pequenas e foram usadas somente neste laboratório.

### 5. Teste com Medusa

Executei o Medusa contra o serviço SMB:

```bash
medusa -h 192.168.56.102 -U users.txt -P passwords.txt -M smbnt -t 1
```

A ferramenta encontrou a seguinte combinação:

- Usuário: `msfadmin`
- Senha: `msfadmin`

O Medusa apresentou o status `SUCCESS (ADMIN$ - Access Allowed)`. Isso indicou que a combinação foi aceita pelo teste do Medusa para o compartilhamento administrativo.

### 6. Verificação com SMBClient

Depois, usei o SMBClient para conferir a autenticação encontrada:

```bash
smbclient //192.168.56.102/ADMIN$ -U msfadmin
```

A autenticação foi aceita, mas ao tentar listar o conteúdo com `ls`, recebi:

```text
NT_STATUS_NETWORK_ACCESS_DENIED
```

Em seguida, listei os compartilhamentos com o usuário autenticado:

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

O resultado mostrou também o compartilhamento `msfadmin`, identificado como `Disk`.

Testei o acesso a esse diretório:

```bash
smbclient //192.168.56.102/msfadmin -U msfadmin
```

Nesse compartilhamento consegui executar `ls` e visualizar nomes de arquivos e diretórios, incluindo `.ssh`, `.profile`, `.rhosts`, `.bash_history` e `vulnerable`.

## Resultados observados

Durante a atividade, observei que:

- As portas 139 e 445 estavam abertas.
- Foi possível listar compartilhamentos sem autenticação.
- O acesso anônimo ao compartilhamento `tmp` foi permitido.
- O Enum4linux conseguiu obter uma lista de usuários.
- O Medusa encontrou a combinação `msfadmin` / `msfadmin`.
- O SMBClient aceitou a autenticação no `ADMIN$`, mas negou a listagem do conteúdo.
- O usuário `msfadmin` conseguiu acessar e listar o próprio compartilhamento.

Uma coisa que aprendi nessa etapa é que conseguir autenticar não significa necessariamente ter permissão para executar todas as ações em um compartilhamento. O resultado do Medusa e a tentativa de listagem pelo SMBClient mostraram essa diferença.

## Recomendações de segurança

Com base no que foi observado, algumas medidas que podem ajudar a proteger um servidor SMB são:

- Trocar senhas padrão e utilizar senhas fortes.
- Desabilitar o acesso anônimo quando ele não for necessário.
- Revisar as permissões de cada compartilhamento.
- Conceder acesso somente a quem realmente precisa.
- Desabilitar versões antigas do SMB, como SMBv1, quando não forem necessárias.
- Monitorar tentativas repetidas de autenticação.
- Restringir as portas 139 e 445 por regras de firewall, permitindo acesso apenas a redes e dispositivos autorizados.

## Conclusão

Com esse desafio consegui praticar o uso do Nmap, Enum4linux, Medusa e SMBClient. Também entendi melhor como funciona a enumeração do SMB, como testar credenciais em um ambiente controlado e como as permissões podem limitar o acesso mesmo depois de uma autenticação bem-sucedida.

Ainda estou no começo dos estudos de cibersegurança, mas a atividade ajudou a transformar alguns conceitos em prática e mostrou a importância de configurar corretamente usuários, senhas e compartilhamentos.

## Evidências

As capturas de tela feitas durante o laboratório estão na pasta [`images/`](images/). Elas registram as etapas e os resultados observados.

## Arquivos do projeto

- `README.md`: documentação do desafio.
- `users.txt`: lista de usuários utilizada no teste.
- `passwords.txt`: lista de senhas utilizada no teste.
- `images/`: capturas de tela do laboratório.
