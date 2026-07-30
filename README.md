# ControlLab

Sistema de gestão de laboratório de informática escolar: o professor acompanha e
controla as máquinas dos alunos a partir do próprio computador — visualizar telas
ao vivo, bloquear/desbloquear, travar teclado, enviar mensagens, abrir uma URL em
todas e transmitir a própria tela. Funciona **100% na rede local**, sem nuvem.

## Download

Baixe o instalador na página de **[Releases](../../releases)**:
**`ControlLab-Setup.exe`** — um único instalador para os dois papéis.

## Como instalar

Ao abrir o instalador, escolha o tipo de máquina:

### 1. No computador do PROFESSOR (servidor)
1. Rode `ControlLab-Setup.exe` e escolha **PROFESSOR**.
2. Na primeira execução, o programa gera automaticamente a **identidade desta
   escola** (certificado + chave próprios) e libera o firewall.
3. Deixe este computador com **IP fixo** na rede (recomendado).
4. No painel, clique em **"Gerar pendrive de instalação"** — uma pasta é criada
   com o instalador + a identidade da escola. Copie-a para um pendrive.

### 2. Em cada máquina de ALUNO
1. A partir do pendrive, rode `ControlLab-Setup.exe` e escolha **ALUNO**.
2. Pronto — a máquina aparece no painel do professor em ~30 segundos.
   (Não é preciso digitar nada.)

## Segurança

- Comunicação **criptografada (TLS)** com certificado fixado.
- **Identidade própria por escola**: uma escola nunca controla as máquinas de
  outra. A identidade é gerada localmente, no primeiro uso do Professor.
- Sem gravação de tela — apenas transmissão ao vivo durante a aula.

## Requisitos

Windows. Não é necessário instalar mais nada (o instalador é autossuficiente).
