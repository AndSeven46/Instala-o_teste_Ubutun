# Tutorial 1 - Instala-o_teste_Ubutun_Gerenciamento_De_pacotes
Tutorial aula para instalção do sitema Linux no Window e criação de diretórios e instalação de ferramentes de testes para HDL.

**Autor:** André Felipe

---

## 1. Instalação do WSL e distribuição Ubuntu

Abra o **PowerShell** no modo de administrador clicando com o botão direito do mouse e selecionando "Executar como administrador". Insira o comando abaixo e reinicie o computador:
Após a instalação será solicitado um usuário e senha.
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
## 4. Gerenciamento de pacotes apt
O comando apt update atualiza lista de repositórios.

```bash
sudo apt update
```
apt install baixa e instala um pacote.

```bash
sudo apt install neofetch
```
Lista e consegue filtrar as instalações feitas específicas através do comando:

```bash
sudo apt list --installed | grep neofetch
```

Remove um pacote instalado como no exemplo.

```bash
sudo apt remove neofetch
```
## 5. Variáveis de Ambiente

Criar uma variável temporária:

```bash
export MEU_MODULO_HDL=somador4bits
```
```bash
echo $MEU_MODULO_HDL
```
Para tornar váriaveis permanentes use como o exemplo abaixo.
```bash
echo "export MEU_MODULO_HDL=somador4bits" >> ~/.bashrc
```
```bash
echo "alias rodarhdl='make'" >> ~/.bashrc
```
```bash
source ~/.bashrc
```
Para mostrar no terminal use:
```bash
echo $MEU_MODULO_HDL
```
```bash
alias
```
## 6. Manipulação de Logs e Debugging
tail mostra as últimas linhas do log.
```bash
sudo tail /var/log/syslog
```
grep -i filtra independentemente de maiúscula/minúscula.
```bash
sudo grep -i "network" /var/log/syslog
```
## 7. Criando um Mini-Projeto HDL

Crie um diretório:
```bash
mkdir projeto_hdl
```
Depois execute
```bash
cd projeto_hdl
```
Criaremos um HDL simples uma porta AND:
```bash
nano and2.v
```
Dentro do nano cole
```bash
module and2 (input a, input b, output y);
    assign y = a & b;
endmodule

```
Salvar com CTRL+O, sair com CTRL+X.

## 8. Criando um Makefile Funcional

Crie o Makefile:
```bash
nano Makefile
```
Cole dentro do Makefile
```bash
all:
	echo "Compilando módulo HDL: $$MEU_MODULO_HDL"
	echo "Simulação fictícia do arquivo and2.v concluída!"

clean:
	echo "Limpando arquivos temporários..."
```
Rodar após colar no nano Makefile:

```bash
make
```
```bash
make clean
```
## 9. Versionamento do Projeto com Git

O Git acompanha a evolução de arquivos, digite na sequência:
No seu terminal, rode estes dois comandos exatamente assim, mas substitua por seu nome e e-mail.

```bash
git config --global user.name "André Feitosa"
```

```bash
git config --global user.email "andre@example.com"
```
```bash
git init
```
```bash
git add and2.v Makefile
```
```bash
git commit -m "Primeiro commit - módulo AND e Makefile"
```
Fazendo alteração no git, rode a sequência:
```bash
echo "// versão 2" >> and2.v
```
```bash
git add and2.v
```
```bash
git commit -m "Atualização do módulo AND"
```
Para ver o histórico:
```bash
git log --oneline
```
