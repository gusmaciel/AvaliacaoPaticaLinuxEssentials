# Avaliação Prática – Linux Essentials com Automação Ansible

## 📘 Descrição

Este repositório contém uma avaliação prática para alunos do curso Técnico em Redes de Computadores, focada em Linux Essentials. A avaliação abrange tópicos como:

* Instalação e configuração do Debian
* Gerenciamento de pacotes com `apt`
* Configuração de rede (NAT e Host-Only)
* Instalação e configuração do SSH com autenticação por chave
* Manipulação de arquivos e diretórios
* Gerenciamento de usuários e grupos
* Permissionamento de arquivos e diretórios

Além disso, o repositório inclui uma automação utilizando Ansible, composta por roles, plays e playbooks, para corrigir automaticamente as atividades propostas na avaliação.

## ⚙️ Estrutura do Repositório

```
├── playbook.yml
├── roles/
│   ├── usuarios/
│   │   └── tasks/main.yml
│   ├── pacotes/
│   │   └── tasks/main.yml
│   ├── rede/
│   │   └── tasks/main.yml
│   ├── ssh/
│   │   └── tasks/main.yml
│   ├── arquivos/
│   │   └── tasks/main.yml
│   ├── grupos/
│   │   └── tasks/main.yml
│   ├── permissao/
│   │   └── tasks/main.yml
│   └── relatorio/
│       └── tasks/main.yml
└── README.md
```

* **playbook.yml**: Arquivo principal que orquestra a execução das roles.
* **roles/**: Diretório contendo as roles organizadas por tarefa.

  * **usuarios/**: Role para criação e configuração de usuários.
  * **pacotes/**: Role para instalação e atualização de pacotes.
  * **rede/**: Role para configuração de interfaces de rede.
  * **ssh/**: Role para instalação e configuração do SSH.
  * **arquivos/**: Role para manipulação de arquivos e diretórios.
  * **grupos/**: Role para criação e configuração de grupos.
  * **permissao/**: Role para configuração de permissões de arquivos e diretórios.
  * **relatorio/**: Role para geração de relatórios de conformidade.

## 🚀 Como Utilizar

### 1. Preparar o Ambiente

* Clone este repositório:

  ```bash
  git clone https://github.com/seuusuario/avaliacao-pratica-linux-essentials.git
  cd avaliacao-pratica-linux-essentials
  ```

* Importe a máquina virtual fornecida para o seu software de virtualização preferido (VirtualBox, VMware, etc.).

### 2. Executar a Correção com Ansible

#### Pré-requisitos

* Ter o Ansible instalado em sua máquina local.
* Configurar o acesso SSH à máquina virtual com a chave privada correspondente.

#### Passos

1. Edite o arquivo `playbook.yml` para incluir o IP da máquina virtual:

   ```yaml
   - name: Correção da Avaliação Prática
     hosts: all
     become: true
     roles:
       - usuarios
       - pacotes
       - rede
       - ssh
       - arquivos
       - grupos
       - permissao
       - relatorio
   ```

2. Execute o playbook de correção:

   ```bash
   ansible-playbook -i 192.168.56.101, playbook.yml
   ```

   O Ansible irá verificar e corrigir automaticamente as configurações da máquina virtual conforme os critérios da avaliação.

## ✅ Tarefas Avaliadas

A avaliação prática abrange as seguintes tarefas:

1. **Instalação do Debian**: Instalação do sistema operacional Debian a partir de uma imagem ISO.
2. **Gerenciamento de Pacotes**: Uso dos comandos `apt update`, `apt upgrade` e `apt install` para gerenciar pacotes.
3. **Configuração de Rede**: Configuração de interfaces de rede NAT e Host-Only.
4. **Serviço SSH**: Instalação e configuração do SSH com autenticação por chave pública e privada.
5. **Manipulação de Arquivos e Diretórios**: Uso de comandos como `nano`, `cat`, `touch`, `rm`, `mkdir`, `cd`, `ls`, `rmdir`, etc.
6. **Gerenciamento de Usuários e Grupos**: Criação e gerenciamento de usuários e grupos.
7. **Permissionamento**: Configuração de permissões simbólicas e numéricas, além de uso do `umask`.
8. **Geração de Relatórios**: Criação de relatórios de conformidade com as tarefas propostas.

## 🛠️ Tecnologias Utilizadas

* **Sistema Operacional**: Debian
* **Automação**: Ansible
* **Virtualização**: VirtualBox ou VMware
* **Formato de Máquina Virtual**: OVA

## 📄 Licença

Este projeto está licenciado sob a Licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.