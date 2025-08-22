Ambiente e Primeiros Scripts com Python para RPA
A automação de processos robóticos (RPA – Robotic Process Automation) com Python é uma das
habilidades mais promissoras da tecnologia moderna. Ela permite automatizar tarefas repetitivas de
forma programada, economizando tempo e aumentando a produtividade. Para alcançar esse objetivo, o primeiro passo é preparar corretamente o ambiente de desenvolvimento e dar os primeiros
passos com a linguagem Python.
Neste capítulo, vamos guiar você — que está começando na área de tecnologia — pelos primeiros passos para criar um projeto de RPA. Isso inclui a instalação das ferramentas, configuração do
ambiente, criação do primeiro script em Python e publicação em um repositório online. Ao final
da aula, você terá seu ambiente funcional e um código básico publicado no GitHub, pronto para
evoluir nos próximos capítulos.
APRESENTAÇÃO DA DISCIPLINA: FERRAMENTAS
Antes de começar a programar, é fundamental entender a estrutura da disciplina e os recursos
que utilizaremos. Esta disciplina foi estruturada de forma prática e progressiva. Em cada aula, você
desenvolverá um componente de automação com Python, começando por conceitos básicos até
chegar a projetos reais.
As ferramentas principais para este módulo são:
• Python: a linguagem que usaremos para escrever os scripts de automação.
• Visual Studio Code (VS Code): o editor de código leve e poderoso que usaremos para programar.
• Git e GitHub: a tecnologia de controle de versão (Git) e a plataforma de hospedagem de código (GitHub), para manter seu projeto organizado e publicado.
A familiarização com essas ferramentas é essencial, mesmo para quem não tem experiência anterior com programação.
INSTALANDO PYTHON, VS CODE E GIT
Python
O Python é a linguagem escolhida por sua simplicidade e ampla adoção em automação e ciência
de dados. Acesse python.org e baixe a versão mais recente (recomenda-se a versão 3.10 ou superior). Durante a instalação, marque a opção “Add Python to PATH” — isso facilita a execução de
scripts via terminal.
Visual Studio Code
Baixe o VS Code em code.visualstudio.com. Após a instalação, recomendamos instalar extensões
como:
• Python (da Microsoft): para suporte à linguagem.
• Pylance: para autocompletar e análise de código.
• GitLens: para visualizar mudanças de código.
Git
O Git é usado para versionar e compartilhar seu código. Baixe e instale em git-scm.com. Após a
instalação, configure seu usuário:
git config --global user.name “Seu Nome”
git config --global user.email “seuemail@example.com”
CRIANDO O AMBIENTE VIRTUAL E INSTALANDO DEPENDÊNCIAS
Um ambiente virtual isola as dependências do seu projeto para evitar conflitos com outras instalações. Para criar um, abra o terminal na pasta do seu projeto e digite:
python -m venv venv
Esse comando cria uma pasta venv/ com a estrutura do ambiente. Para ativá-lo:
• Windows:
venv\Scripts\activate
• Linux/macOS:
source venv/bin/activate
Você verá o nome do ambiente ativado no terminal. Agora você pode instalar bibliotecas específicas com pip, como faremos nas próximas aulas.
CRIANDO SUA CONTA NO GITHUB E REPOSITÓRIO INICIAL
Se ainda não tem, crie uma conta gratuita em github.com
Depois:
1. Clique em “New repository”.
2. Dê um nome (ex: meu-projeto-rpa) e marque como público ou privado.
3. Marque a opção “Add a README file” para inicializar o repositório.
Agora, com Git instalado e o repositório criado, clone-o no seu computador:
git clone https://github.com/seuusuario/meu-projeto-rpa.git
Acesse a pasta:
cd meu-projeto-rpa
Esse será o local onde você desenvolverá e salvará seus scripts de automação.
ESCREVENDO SEU PRIMEIRO SCRIPT COM PYTHON
Com o ambiente pronto, vamos escrever nosso primeiro script! No VS Code, crie um arquivo chamado meus_dados.py e escreva o seguinte:
nome = “Maria”
idade = 28
profissao = “Analista de Dados”
print(“Nome:”, nome)
print(“Idade:”, idade)
print(“Profissão:”, profissao)
Esse script simples declara três variáveis com dados pessoais e imprime o conteúdo no terminal.
Para executá-lo, digite:
python meus_dados.py
Você verá a saída exibida com as informações.
PUBLICANDO O SCRIPT NO REPOSITÓRIO
Agora que o script está funcionando, vamos publicá-lo no GitHub:
Adicionar o arquivo:
git add meus_dados.py
Criar um commit (salvar a alteração):
git commit -m “Adiciona primeiro script com dados pessoais”
Enviar ao repositório remoto:
git push origin main
Pronto! Agora seu projeto está versionado, online e pronto para continuar crescendo nas próximas aula