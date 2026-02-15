# 1. Escopo:
* Nome: Sistema de Controle e Gestão de Ocorrências Escolares.

O Sistema de Controle e Gestão de Ocorrências Escolares será uma plataforma digital 
que substitui formulários em papel e facilita o registro de advertências. Ele permite que 
professores registrem online e que responsáveis acompanhem tudo por meio de um 
acesso próprio, melhorando a comunicação e reduzindo a burocracia no ambiente 
escolar. Ao matricular o aluno, serão coletados e-mail e senha de acesso dos 
responsáveis, garantindo transparência e rastreamento digital das ocorrências. Essa 
será uma plataforma independente ao suap, podendo haver uma integração no futuro. 
## 2. Instrução do problema ocorrências
Atualmente, o processo disciplinar escolar depende fortemente de papéis físicos. 
Advertências são redigidas manualmente e precisam ser entregues pessoalmente aos 
alunos, que então levam o documento para casa, onde o responsável deve assinar. 
Além disso, responsáveis não possuem acesso digital ao histórico disciplinar do 
aluno.
## 2.1 Problemas a serem resolvidos
|   |   |
|---|---|
| Item | Descrição |
|O problema é:| Uso exagerado de papel e comunicação fragmentada entre escola e responsáveis.|
|O que afeta:| Professores, coordenação pedagógica, responsáveis e alunos.|
|O impacto do problema é:| Perda de documentos, atrasos na comunicação, burocracia e falta de transparência.|
|Uma solução seria:| Criar um software onde, no ato da matrícula, responsáveis recebem login e senha para acompanhar todas as ocorrências registradas digitalmente.|
# 3. Descrição da parte interessada e do usuário
## 3.1 Parte interessada 
|   |   |
|---|---|
|Parte Interessada | Função no Sistema
|Professores:| Registrar ocorrências disciplinares e acompanhar os registros dos alunos.|
|Coordenação:| Revisar, validar e aplicar penalidades conforme as regras da instituição.|
|Gestão Escolar:| Direção, Supervisionar o sistema, analisar relatórios e acompanhar o comportamento geral dos alunos.|
|Equipe Técnica:| TI, Manter o sistema funcionando, garantindo segurança, atualizações e integrações.|
## 3.2 Usuários do sistema
|   |   |
|---|---|
|Usuário| Função no Sistema | Benefício
Responsáveis (Pais/Guardião):| Receber notificações, visualizar ocorrências do aluno e realizar assinaturas eletrônicas.|
|Alunos:| Visualizar suas advertências e acompanhar seu histórico de comportamento.|
|Professores:| Registrar advertências de forma digital e rápida. (Aparece como usuário e como parte interessada, pois usa o sistema diretamente.)|
|Coordenação:| Gerenciar e aprovar ocorrências. (Também aparece como interessado e usuário.)|
|Gestão Escolar:|  Irá acompanhar o uso do sistema pelas outras partes e também monitorar as estatísticas disciplinares através de um filtro por turma ou curso (Aparece como interessado, pois facilitará até mesmo o monitoramento)|
# 4. Visão Geral do produto
O Sistema de Controle e Gestão de Ocorrências Escolares será uma plataforma web 
que centraliza todos os registros disciplinares da instituição. Ele substitui processos 
manuais, elimina o uso excessivo de papel e cria um canal direto entre escola e 
responsáveis, garantindo acesso rápido, seguro e transparente às informações.
## 4.1 Perspectiva do produto
O sistema funcionará como uma solução independente, mas pode ser adaptada para, 
futuramente, integrar-se a plataformas já utilizadas pela instituição (como o SUAP). A 
proposta é modernizar o fluxo de advertências, padronizar os registros e garantir que 
todos os envolvidos tenham acesso organizado às informações.
## 4.2 Resumo dos recursos
- Registro digital de ocorrências e advertências.
- Acesso exclusivo para responsáveis, professores e coordenação.
- Histórico completo de cada aluno em formato digital.
- Notificações automáticas para responsáveis.
- Área administrativa para análise e validação das ocorrências.
- Armazenamento seguro e rastreável de todos os registros.
# 5. Funcionalidades 
- Cadastro de alunos e responsáveis no ato da matrícula.
- Login individual para professores, responsáveis e coordenação.
- Registro digital de advertências.
- Consulta ao histórico de ocorrências.
- Sistema de aprovação/reprovação da coordenação sobre ocorrência.
- Envio automático de notificações aos responsáveis das ocorrências.
- Filtros de busca por aluno, turma, data e tipo de ocorrência.
- Painel administrativo com visão geral dos registros.
- Assinatura ou confirmação eletrônica do responsável.
- Geração de relatórios para a gestão escolar (direção geral e direção de ensino)
# 6. Diagrama
## 6.1 Diagrama de classes 

<div align-"center">
<img src="https://github.com/user-attachments/assets/2d917a05-c4f3-4356-a7b4-94be947b4b00" width="1000px"
</div>

## Informações de cada classes
|   |   |   |
|---|---|---|
| Classe | Atributos | Descrição |
|Aluno| matricula, turma, curso, responsável| Representação do aluno envolvido |
|Coordenador| disciplina, turmas | Cargo do Servidor |
|Professor| disciplina, turmas | Cargo do Servidor |
|Pessoa| id, login, senha, nome, email, contato | É a superclasse que representa qualquer individuo que interage com o sistema escolar|
|Curso| nome, coordenador | Curso onde o aluno está matriculado  |
|Turma| id, nome, ano, curso | Classe usada para agrupar os alunos que compartilham das mesmas disciplnas e periodo |
|Penalidade| id, tipo, descrição, dataInicial, dataFinal, status, ocorrencia | Representa a consequência aplicada a um aluno após uma ocorrência disciplinar ser aprovada |
|HistóricoAluno| id, dataAlterações, ação, detalhes | Registro cronológico da vida disciplinar do aluno |
|Assinatura| id, dataAssinatura, status| Representa a confirmação eletrônica de que o responsável está ciente sobre a ocorrência |

## 6.2 Diagrama de casos de uso
<div align-"center">
<img src="https://github.com/user-attachments/assets/b73faeab-1d4f-439c-8f85-92e932212f8f" width="600px"
</div>


## 6.3 Fluxo de casos de uso.
## Ator: Professor  

Fluxo Principal de registro de ocorrências. 

    Professor acessa o sistema com seu login. 

    Seleciona a opção Registrar Ocorrência. 

    Escolhe o aluno na lista. 

    Preenche os detalhes da ocorrência (tipo, descrição, data). 

    Envia o registro. 

    O sistema encaminha a ocorrência para a Coordenação, que decidirá aprovar ou reprovar. 

## Ator: Coordenação 

    Acessa o sistema de forma coordenada e também ter acesso a outras funcionalidades oriundas do mesmo.
    
    Ele também valida a ocorrência registrada pelo professor

    Tem o poder de recusar a ocorrência com justificativa

    Caso a ocorrência seja aprovada por ele, a penalidade é gerada

    Tem o poder de suspender a penalidade que está ativa

    Tem o poder de verificar as ocorrências de cada aluno através da filtragem por curso e turma

    Tem acesso completo ao histórico do aluno e confirma a penalidade.

## Ator: Aluno

   Tem o poder de visualizar as penalidades aplicadas a ele.

   Consegue visualizar as advertências recebidas

   E também consegue acompanhar todo o próprio histórico escolar

## Ator: Responsável

   Confirma que tem noção da ocorrência com a assinatura eletrônica

   Consegue visualizar todas as ocorrências existentes do seu dependente

   Recebe a notificação automaticamente sobre as ocorrências recebidas pelo seu dependente

## Ator: Gestão Escolar

   Consegue acompanhar o uso do sistema pelas outras partes

   Visualiza relatórios de ocorrências e penalidades

   Consegue também monitorar as estatísticas disciplinares através de um filtro por turma ou curso

   
# 7. Restrições 
## 7.1 Restrições de design 
- Interface deve ser simples e compatível com dispositivos móveis, principalmente 
intuitiva, adaptável para o uso de diferentes faixa etárias.
- Layout padronizado para todas as páginas.
## 7.2 Restrições de segurança
- Autenticação obrigatória para todos os usuários.
- Controle de permissões por perfil (responsável, professor, coordenação, direção).
- Histórico de alterações para manter rastreabilidade.
## 7.3 Restrições de metodologia (ferramentas)
- Desenvolvimento web utilizando ferramentas e linguagens definidas pela equipe de 
TI.
- Sistema hospedado em servidor institucional e que pode ser integrado não penas ao 
Suap, como também para outras demandas institucionais.
- Registro de ocorrências deve seguir normas internas da escola.(Organização didática)
- Atualizações e manutenções devem ser feitas pela equipe técnica autorizada