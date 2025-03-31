# Levantamento de Requisitos do Sistema de Streaming - PrimeFlix 🎬

## 1. Funcionalidade 🔧
- **Cadastro e Gerenciamento de Contas:**
  - O sistema deve permitir que usuários criem, editem e excluam contas.
  - Deve permitir que usuários se autentiquem via login (e-mail e senha) e definam seus perfis (usuário comum, cliente/produtor ou anunciante).

- **Consumo de Conteúdo:**
  - O sistema deve permitir que os usuários naveguem, busquem e assistam a conteúdos (filmes, séries, etc.) com suporte a diferentes resoluções e modos de reprodução (online e offline).
  - Deve permitir avaliações e comentários que influenciem recomendações futuras.

- **Gerenciamento de Conteúdo pelos Produtores:**
  - Produtores (clientes) devem poder enviar conteúdos, inserir metadados (título, descrição, categoria) e acompanhar o desempenho dos seus materiais.
  - O sistema deve suportar o licenciamento e a organização de conteúdos em séries, temporadas e episódios.

- **Gestão de Anúncios e Campanhas Publicitárias:**
  - Anunciantes podem criar e gerenciar campanhas publicitárias, definindo a segmentação e acompanhando métricas de desempenho.
  - O sistema deve exibir anúncios para usuários de contas gratuitas, conforme segmentação definida.

- **Integração de Pagamentos:**
  - O sistema deve integrar métodos de pagamento (cartão de crédito, débito, PIX) para assinaturas e licenciamento.

## 2. Usabilidade 🖥️
- Interface intuitiva e responsiva, compatível com dispositivos móveis, tablets, desktops e smart TVs.
- Opções de acessibilidade, como legendas, audiodescrição e ajustes de contraste.
- Sistema de busca eficiente com filtros avançados.
- Processos de cadastro e login simples e rápidos, com possibilidade de integração com redes sociais.

## 3. Confiabilidade 🛡️
- Disponibilidade mínima de 99,5%.
- Mecanismos automáticos de recuperação de falhas e backup periódico dos dados críticos.
- Criptografia para proteção de senhas e dados sensíveis.
- Conformidade com a LGPD para proteção de dados dos usuários.

## 4. Desempenho ⚡
- Tempo de resposta inferior a 3 segundos para o início da reprodução de conteúdos.
- Suporte a até 1 milhão de usuários simultâneos.
- Reprodução de vídeos em múltiplas resoluções (480p, 720p, 1080p, 4K).
- Uso de cache e CDN para otimização da entrega de vídeos.
- Minimização do consumo de largura de banda em dispositivos móveis.

## 5. Facilidade de Suporte e Manutenção 🛠️
- Arquitetura modular para facilitar manutenção e atualizações sem interrupção do serviço.
- Sistema configurável, permitindo alterações nas regras de negócio sem a necessidade de mudanças no código.
- Documentação completa para desenvolvedores e administradores.

## 6. Categorias Extras 🔥
- **Implementação:**
  - Utilização de microservices e frameworks modernos para escalabilidade e eficiência.
  - Banco de dados com suporte a armazenamento distribuído para alta disponibilidade.
- **Interface:**
  - Disponibilização de APIs para integração com sistemas externos e players de terceiros.
- **Operações:**
  - Monitoramento em tempo real de métricas (tempo de resposta, consumo de recursos, taxa de erro) e armazenamento de logs para análise.
- **Empacotamento:**
  - Diferentes modelos de assinatura, incluindo planos gratuitos com anúncios e pagos sem anúncios.
- **Questões Legais:**
  - Conformidade com as leis de direitos autorais.
  - Controle de acesso baseado em região (geoblocking) conforme necessário.

---

# Especificação de Requisitos – PrimeFlix 📊

## 1. Introdução 📝
Apresentação da especificação dos requisitos do sistema **PrimeFlix**, uma plataforma de streaming integrada com IA, que oferece conteúdos globais, interatividade social e uma experiência personalizada para os usuários. A especificação está dividida em requisitos funcionais (representados por casos de uso), requisitos não funcionais e regras de negócio, garantindo que todas as necessidades dos stakeholders sejam registradas de forma clara e rastreável.

---

## 2. Requisitos Funcionais 🛠️

Os requisitos funcionais descrevem as capacidades que o sistema deve oferecer e são formalizados com base nos casos de uso identificados.

### 2.1. Cadastro e Gerenciamento de Contas
- **ID:** RF001  
  **Título:** Cadastro de Usuário  
  **Descrição:** O sistema deve permitir que novos usuários criem uma conta, informando dados pessoais (e-mail, senha, nome, etc.) e selecionem o tipo de conta (usuário comum, cliente/produtor ou anunciante).  
  **Critérios de Aceitação:**  
  - Validação de e-mail e senha conforme requisitos mínimos.  
  - Mensagem de confirmação exibida após o cadastro bem-sucedido.  
  **Caso de Uso Relacionado:** UC-01 – Cadastro de Usuário.

- **ID:** RF002  
  **Título:** Login e Autenticação  
  **Descrição:** O sistema deve permitir que os usuários efetuem login utilizando e-mail e senha, garantindo acesso seguro à plataforma.  
  **Critérios de Aceitação:**  
  - Validação das credenciais de acesso.  
  - Exibição de mensagem informativa em caso de falha na autenticação.  
  **Caso de Uso Relacionado:** UC-02 – Login do Usuário.

### 2.2. Consumo de Conteúdo e Interação
- **ID:** RF003  
  **Título:** Consumo de Conteúdo  
  **Descrição:** O sistema deve permitir que os usuários naveguem e assistam a conteúdos (filmes, séries, etc.), suportando diferentes resoluções e modos de reprodução (online e offline).  
  **Critérios de Aceitação:**  
  - Início da reprodução em menos de 3 segundos.  
  - Controles de player para volume, qualidade e legendas.  
  **Caso de Uso Relacionado:** UC-03 – Consumo de Conteúdo.

- **ID:** RF004  
  **Título:** Avaliação e Comentários  
  **Descrição:** Após assistir ao conteúdo, o sistema deve permitir que os usuários avaliem e comentem, influenciando futuras recomendações.  
  **Critérios de Aceitação:**  
  - Permite avaliação somente após o usuário assistir a pelo menos 50% do conteúdo.  
  - Comentários são moderados e organizados de forma clara.  
  **Caso de Uso Relacionado:** UC-04 – Avaliação e Comentários.

### 2.3. Gerenciamento de Conteúdo pelos Produtores
- **ID:** RF005  
  **Título:** Envio e Gerenciamento de Conteúdo  
  **Descrição:** Produtores (clientes) devem poder enviar conteúdos, inserir metadados (título, descrição, categoria) e gerenciar seus materiais na plataforma.  
  **Critérios de Aceitação:**  
  - Validação dos metadados e formato dos arquivos enviados.  
  - Disponibilização de um painel com métricas de desempenho.  
  **Caso de Uso Relacionado:** UC-05 – Envio e Gerenciamento de Conteúdo.

### 2.4. Gestão de Anúncios e Campanhas Publicitárias
- **ID:** RF006  
  **Título:** Criação e Monitoramento de Campanhas  
  **Descrição:** O sistema deve permitir que anunciantes criem campanhas publicitárias, definam segmentações e acompanhem métricas de desempenho dos anúncios.  
  **Critérios de Aceitação:**  
  - Campanhas devem ser aprovadas via moderação antes de veiculação.  
  - Relatórios de desempenho devem ser gerados em tempo real.  
  **Caso de Uso Relacionado:** UC-06 – Gestão de Anúncios.

---

## 3. Requisitos Não Funcionais 🛠️

Estes requisitos definem atributos de qualidade e condições que o sistema deve cumprir.

# Especificação de Requisitos – PrimeFlix 📊

## 3. Requisitos Não Funcionais 🛠️

### Segurança 🔒
- **Autenticação de Usuários:**
  - Toda utilização requer autenticação do usuário através de login (e-mail e senha).
  - Mensalmente, os usuários devem realizar a alteração da senha de acesso ao sistema.
  - Para usuários da gerência (administradores e produtores), a autenticação será realizada utilizando duplo fator de verificação.

### Usabilidade 🖥️

#### Fatores Humanos
- **Visibilidade:**
  - O cliente será capaz de visualizar o conteúdo em diferentes dispositivos, incluindo televisores, monitores de computadores e dispositivos móveis. Dessa forma:
    - O texto deve ser facilmente legível a uma distância de um metro, principalmente em telas de televisores e dispositivos maiores.
    - Cores associadas com formas comuns de daltonismo devem ser evitadas.
- **Experiência do Usuário:**
  - O objetivo é proporcionar uma navegação rápida e intuitiva, minimizando a frustração do usuário. Para isso:
    - Velocidade, facilidade de navegação e processamento isento de erros são de importância primordial.
    - O processo de login e navegação deve ser ágil e sem complicações, mantendo o usuário focado no conteúdo.
  - Para usuários de dispositivos móveis, sinais e alertas devem ser informados por sons, além de alertas visuais, especialmente em contextos como cancelamento de uma operação ou falhas na reprodução.

### Confiabilidade 🛡️

#### Facilidade de Recuperação
- **Recuperação de Falhas:**
  - Se ocorrer uma falha no uso de um serviço externo (autorização de pagamento, sistema de contabilidade, etc.), o sistema tentará resolver o problema com uma solução local. Por exemplo, armazenando informações temporariamente para seguir com a operação, permitindo que o processo de compra ou consumo de conteúdo continue até que o problema seja resolvido.

### Desempenho ⚡

#### Velocidade de Processamento
- **Autorização de Pagamento:**
  - Conforme mencionado, a agilidade no processamento das vendas (ou na realização de transações) é fundamental. Para transações financeiras, como autorização de pagamento:
    - O objetivo é obter uma autorização de pagamento em menos de 1 minuto, em 90% das vezes.
  - O sistema deve ser capaz de processar transações financeiras e de consumo de conteúdo de forma rápida e eficiente, sem causar atrasos significativos.


## 4. Regras de Negócio 📏

As regras de negócio definem as condições e restrições para o funcionamento do sistema, garantindo conformidade com as políticas e processos definidos.

- **RN001:** Apenas usuários autenticados podem acessar conteúdos pagos.
- **RN002:** Anúncios serão exibidos exclusivamente para usuários com contas gratuitas.
- **RN003:** O preço do licenciamento de conteúdo será definido por contrato entre o produtor e a plataforma.
- **RN004:** Produtores terão acesso a relatórios detalhados de desempenho dos seus conteúdos.
- **RN005:** Avaliações de conteúdo serão permitidas somente após o usuário ter assistido a pelo menos 50% do material.
- **RN006:** Pagamento de assinaturas deve ser recorrente, com possibilidade de cancelamento a qualquer momento.
- **RN007:** Conteúdos exibidos devem respeitar a classificação indicativa e as leis de direitos autorais.
- **RN008:** Campanhas publicitárias criadas por anunciantes passarão por um processo de moderação antes da veiculação.
