# Instala-o_teste_Ubutun
Tutorial aula para instalção do sitema Linux no Window e criação de diretórios e instalação de ferramentes de testes para HDL.

**Autor:** André Felipe

---

## 1. Instalação do WSL e distribuição Ubuntu

Abra o **PowerShell** no modo de administrador clicando com o botão direito do mouse e selecionando "Executar como administrador". Insira o comando abaixo e reinicie o computador:

```bash
wsl --install

```
Esse comando habilitará os recursos necessários para executar o WSL e instalar a distribuição do Ubuntu do Linux.

## 2. Alterar a distribuição padrão do Linux instalada

Por padrão, a distribuição instalada do Linux será o Ubuntu. Isso pode ser alterado usando o -d sinalizador.
Para alterar a distribuição instalada, insira:
```bash
wsl.exe --install [Distro]

```
Para ver uma lista das distribuições disponíveis do Linux disponíveis para download por meio da loja online, insira:
```bash
wsl.exe --list --online
```
## 3.Verificar qual versão do WSL você está executando
Você pode listar as distribuições instaladas do Linux e verificar se a versão do WSL está definida inserindo o comando:
```bash
wsl.exe --list --verbose
```





