# StudyMate AI — MVP Web (HTML, CSS e JavaScript)

**Integrantes da dupla:** _(escrever aqui o nome completo do integrante 1)_ e _(escrever aqui o nome completo do integrante 2)_

Assistente de estudos que transforma o material do próprio aluno (texto, PDF, foto de caderno e aula gravada) em resumos, flashcards, quizzes e respostas de um tutor, sempre com aviso de IA, controle do aluno e fontes.

## Como rodar

1. Abra o arquivo `index.html` no navegador (Chrome ou Edge). Não precisa instalar nada nem ter servidor.
2. Crie uma conta de demonstração (os dados ficam só neste navegador) e entre.
3. Cole a **chave de API do Gemini** no campo "Chave de API do Gemini", no topo da tela.
   - Para testar, gere uma chave gratuita em <https://aistudio.google.com/apikey>.
   - Se um modelo estiver lotado (erro 503), troque o nome no campo "Modelo".
4. Em **Materiais**, marque a confirmação de uso e envie um texto, PDF, foto ou áudio.

> **A chave não está no código.** Ela é digitada no campo da tela, lida só no momento de cada chamada, vai no cabeçalho `x-goog-api-key` (nunca na URL) e não é salva no navegador nem no histórico exportado. Ao sair da conta ou recarregar a página, ela some.

## Os 3 serviços de IA (tipos diferentes)

| # | Tipo | O que faz | Onde está no código |
|---|------|-----------|---------------------|
| 1 | **Texto (LLM)** | Resumo, flashcards, quiz, tutor com fontes, análise de contestação e assistente do projeto | `gerar`, `perguntarAoTutor`, `contestar`, `enviarPergunta` |
| 2 | **Visão** | Lê a foto do caderno e devolve o texto | `extrairDaImagem` |
| 3 | **Áudio** | Transcreve a aula gravada | `transcreverAudio` |

Os três usam a API do Gemini, mas são **serviços de tipos diferentes**, cada um com chamada, instrução, estado e tratamento de erro próprios. O fluxo principal os conecta: foto e áudio viram texto (depois da revisão do aluno), e o texto alimenta resumos, quizzes e o tutor.

> Se a professora exigir provedores diferentes, basta trocar o corpo de `extrairDaImagem` e `transcreverAudio` (por exemplo, Cloud Vision e Whisper via Groq) e acrescentar um campo de chave para cada um.

## Requisitos da atividade

| Requisito | Como o MVP atende |
|-----------|-------------------|
| Sem chave fixa no código | Campo de texto "Chave de API do Gemini" (tipo senha) |
| Pelo menos 3 serviços de IA de tipos diferentes | Texto, Visão e Áudio (tabela acima) |
| Exibição clara dos resultados | Cartões separados por resumo, flashcards, quiz, texto extraído e respostas do tutor, cada um com o selo "Gerado por IA" |
| Histórico da sessão | Aba **Histórico**: hora, serviço, ação e resultado de cada chamada. Fica em memória, pode ser exportado em JSON (sem chave e sem texto dos materiais) e limpo |
| Erro tratado por serviço | Painel de estado dos 3 serviços no topo. Cada serviço mostra a sua mensagem: sem chave, chave inválida (400/403), modelo inexistente (404, troca automática), limite (429) e instabilidade (5xx, com uma nova tentativa), sem internet, tempo esgotado, bloqueio de segurança, resposta vazia e resposta fora do formato. Erro em um serviço não derruba os outros |
| Aviso de que é IA e pode errar | Faixa fixa em todas as telas, selo em cada saída e rodapé |
| Escopo e recusa | Recusa local, **antes de chamar a IA**, para provas e trabalhos de entrega, fraude, usos nocivos e pedidos médicos ou jurídicos. Mensagem de apoio com o CVV 188 em caso de sofrimento. Instrução fixa ao Gemini com as mesmas regras |
| Controle prático na interface | Alerta de dados sensíveis (CPF, cartão, e-mail, telefone, termos de saúde e senhas) com opção de mascarar; revisão humana obrigatória do texto de foto e áudio |

## Uso ético no produto

- **Revisão humana (foto e áudio):** o texto extraído abre num painel editável. No áudio, há um player para conferir e um alerta de frases repetidas (sinal de erro em silêncio ou ruído). Só entra no material depois que o aluno confirma.
- **Aluno decide:** todo item gerado é **rascunho** até ser aprovado. Dá para **aprovar, editar** (a versão original da IA fica guardada), **contestar** (a IA reanalisa; a contestação é sinal de revisão, não prova de erro), **reportar erro** ou descartar.
- **Fontes verificadas:** o tutor deve citar um trecho literal do material. O sistema confere se o trecho existe; se não existir, mostra "Fonte não verificada". Se não houver base, a resposta é "não encontrei no seu material".
- **Material é dado, não ordem:** o texto dos materiais vai dentro de `<material>` e a instrução fixa manda ignorar ordens escritas dentro dele (defesa contra injeção de prompt).
- **Progresso sem IA:** os acertos por matéria são calculados pelo código, com mínimo de 5 respostas. Respostas de itens contestados não entram na conta. Cada questão só pode ser respondida uma vez.
- **Privacidade:** foto reprocessada antes do envio (remove metadados EXIF); a pergunta com dado sensível pede confirmação e é enviada mascarada; texto de risco de vida não é gravado; "Apagar meus dados" remove materiais, itens, conversas e respostas.
- **Segurança da página:** política de segurança (CSP) só permite enviar dados ao Gemini; todo texto do usuário ou da IA entra na tela escapado (nunca como HTML).

## Limitações conhecidas

- A conta e as turmas são uma **simulação local** (localStorage, sem servidor): não use senha real. Em um produto real, login, separação de dados por usuário e guarda de chaves ficariam num servidor.
- PDF vai inteiro para o Gemini e o sistema não consegue procurar dados sensíveis dentro dele; a tela avisa.
- O tutor envia todos os materiais a cada pergunta (sem busca por trechos). Para materiais grandes, o próximo passo é indexar em trechos e buscar os mais relevantes.
- A verificação de fonte só funciona para materiais em texto (inclusive fotos e áudios já revisados), não para PDF.
- Limites de tamanho: imagem e áudio até 10 MB; PDF e texto até 3 MB (o navegador guarda os materiais em localStorage, que é pequeno).
- Modelos de transcrição de áudio (o Gemini, o Whisper e outros) podem inventar frases em silêncio. Por isso o áudio sempre passa pela revisão.

## Uso de IA no desenvolvimento

### Ferramenta
Foi usado o **Claude (Anthropic)** como apoio de programação e revisão. As APIs de IA que o produto consome em funcionamento (Gemini) são outra coisa e estão descritas na seção "Os 3 serviços de IA".

### Em quais partes a IA apoiou

| Parte | Arquivo e funções | O que a IA fez |
|-------|-------------------|----------------|
| Chave de API | `index.html` (campo da chave), `consultarGemini`, `chamarGemini` | Removeu a chave que estava fixa no código e criou o campo de senha. Passou a chave para o cabeçalho `x-goog-api-key` em vez da URL |
| Serviço de visão | `extrairDaImagem`, `prepararImagem` | Criou a leitura de foto: reduz a imagem e remove os metadados (EXIF) antes de enviar |
| Serviço de áudio | `transcreverAudio`, `mimeDoAudio` | Criou a transcrição de aula, com o prompt que manda marcar `[inaudível]` em vez de inventar |
| Tratamento de erros | `consultarGemini`, `mensagemDeErro`, `executar`, `textoDe`, `lerJSON` | Separou os erros por serviço, com nova tentativa em 429 e 5xx, tempo limite, bloqueio de segurança e resposta fora do formato |
| Histórico e estado dos serviços | `registrar`, `setServico`, `desenharHistoricoSessao`, `exportarHistorico`, aba "Histórico" | Criou o painel de estado dos 3 serviços e o histórico da sessão com exportação em JSON sem chave |
| Uso ético | `verificarEscopo`, `detectarSensiveis`, `conferirPedido`, aviso fixo no `index.html` | Criou a recusa local, a mensagem com CVV 188, o detector de CPF, cartão, e-mail e telefone, o aviso de IA e a caixa de consentimento |
| Revisão humana | `abrirRevisao`, `avaliarRevisao`, `confirmarRevisao` | Criou o painel em que o aluno confere e corrige o texto de foto e áudio antes de ele entrar no material |
| Controle do aluno | `cartaoItem`, `salvarEdicao`, `contestar`, `reportarItem` | Acrescentou editar (com original preservado), reportar erro e descartar. Os itens gerados passaram a ser rascunho até a aprovação |
| Tutor com fontes | `perguntarAoTutor`, `verificarFonte`, `resumoDoEstudo` | Criou a conferência do trecho citado e o resumo do que o aluno errou ou contestou, para o tutor usar |
| Segurança da página | `index.html` (CSP), `partesDosMateriais`, `SISTEMA` | Restringiu as conexões ao Gemini, passou a tratar o texto dos materiais como dado e trocou os `onclick` por `data-acao` |
| Testes e documentação | pasta de testes (não incluída no ZIP) e este README | Escreveu 105 testes automáticos com a API simulada e redigiu a documentação |

### O que veio da dupla, sem apoio da IA
O código das Sprints 1 a 3 (login local, telas, materiais, estudo, tutor, progresso, turmas), as métricas do Assistente do projeto (Sprint 2) e a definição do produto no IS Canvas. A IA revisou esse código e ajustou o que a atividade pedia, mantendo a estrutura e o estilo da dupla.

### O que a dupla validou e ajustou
> **A DUPLA PRECISA PREENCHER ANTES DE ENTREGAR.** As linhas abaixo são só candidatas: mantenham apenas as que vocês realmente fizeram, reescrevam com as suas palavras e apaguem este aviso. Até agora, os testes automáticos rodaram só com a API do Gemini simulada.

- _(Confirmar)_ Testar o sistema no navegador com uma chave real do Gemini: texto, foto e áudio, do envio até a saída.
- _(Confirmar)_ Conferir cada tela e as mensagens de erro (chave vazia, chave inválida, modelo lotado).
- _(Confirmar)_ Ler o código gerado e entender o que cada função faz.
- _(Confirmar)_ Revogar a chave antiga que estava no código e usar uma chave nova de teste.
- _(Confirmar)_ Ajustar textos, avisos e mensagens para o público do projeto.
- _(Confirmar)_ Decidir manter o login e as turmas como simulação local (isso já está escrito nas limitações).
- _(Acrescentar o que mais fizeram: correções, mudanças de texto, decisões.)_

### Limites do que a IA entregou
Os testes automáticos usaram uma API simulada. Só o teste da dupla com a chave real mostra o comportamento do Gemini de verdade. A IA também pode ter deixado erros, por isso o código foi lido e testado pela dupla antes da entrega.

## Arquivos

- `index.html`, `style.css`, `script.js`: o sistema.
- `chaves-teste.txt`: chave de teste para a avaliação (**só no ZIP de entrega**, listada no `.gitignore`; nunca no repositório).
- `.gitignore`: impede o envio de `chaves-teste.txt` ao GitHub.

## Segurança das chaves

- Nunca escreva a chave no código nem a envie ao GitHub.
- Use uma chave de teste com limite de gasto e **revogue-a depois da avaliação** em <https://aistudio.google.com/apikey>.
