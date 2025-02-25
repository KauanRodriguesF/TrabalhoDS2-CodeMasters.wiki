# **TG1 - Cenário de Negócio, Concepção do Sistema e Modelo de Caso de Uso**

## **Serviço de Streaming com Funções Extras**

### **1 - Problema ou Oportunidade Percebida**
**➡️Problema:** Saturação de serviços de streaming genéricos com baixa personalização e diversidade de conteúdo.  
**➡️Oportunidade:** Crescente demanda por plataformas que combinem conteúdo global e local, com recomendações hiper personalizadas e interatividade em tempo real.

### **2 - Justificativa para a Demanda**
📈Aumento do consumo de streaming (40% da população global em 2023) e necessidade de diferenciação via IA, curadoria multicultural e integração de funcionalidades sociais (ex: watch parties).

### **3 - Descrição Sucinta do Produto**
**Plataforma de streaming com:**
- ✅Algoritmo de IA para recomendações personalizadas.
- ✅Catálogo diversificado (filmes, séries, conteúdos regionais, podcasts).
- ✅Modo offline e streaming em 4K/HDR.
- ✅Ferramentas sociais (compartilhamento, comentários em tempo real).
- ✅Integração com dispositivos IoT (ex: smart TVs, assistentes virtuais).

### **4 - Clientes e Usuários**
- **👥Clientes:** Produtores de conteúdo (estúdios, gravadoras).
- **👤Usuários:** Assinantes ou usuários gratuitos (consumidores de conteúdo).
- **💻Equipe de Desenvolvimento:** Engenheiros, designers e especialistas.
- **📢Anunciantes:** Empresas que compram anúncios.

### **5 - Critérios de Qualidade**
- **🚀Desempenho:** Streaming sem interrupções.
- **📊Escalabilidade:** Suporte a milhões de usuários.
- **🎨Usabilidade:** Interface intuitiva.
- **🔒Segurança:** Proteção de dados pessoais.
- **📺Qualidade do Conteúdo:** Alta definição.
- **🤖Personalização:** Recomendações baseadas em IA.
- **👥Funcionalidades Sociais:** Ferramentas como watch parties para interação entre usuários.

## **1. Casos de Uso de Negócio por Ator**
### **Fronteira:**
📌Plataforma de streaming (onde os usuários acessam o conteúdo e interagem com o sistema).

### **Atores Principais:**
👤Usuário, 🛠️Equipe Desenvolvimento, 🎬Clientes, 🎧Anunciantes.

![image](https://github.com/user-attachments/assets/05341223-fb5e-444a-8a75-cd62d794ba8c)


## **2. Descrição Resumida dos Casos de Uso**
#### **Clientes**
- **➡️Licenciar Conteúdo**  
  O cliente acessa a plataforma e escolhe a opção de licenciamento. O sistema solicita as informações do contrato e conteúdo. O cliente envia os dados e o sistema registra o licenciamento.
- **➡️Criar Material**  
  O cliente faz upload do novo conteúdo na plataforma. O sistema solicita os metadados do material, como título, descrição e categoria. O cliente envia as informações, e o sistema armazena o conteúdo.
- **➡️Monitorar Performance**  
  O cliente acessa o painel de métricas. O sistema exibe relatórios de desempenho do conteúdo, como visualizações e receita gerada. O cliente analisa as métricas e toma decisões baseadas nos resultados.
- **➡️Produzir Filmes**  
  O cliente cria um novo projeto de filme, inserindo informações sobre o conceito, cronograma e equipe de produção. O sistema solicita aprovação do conteúdo e registra o andamento do projeto. O cliente pode acompanhar o progresso.

#### **Usuários**
- **➡️Consumir Conteúdo**  
  O usuário navega pelo catálogo de filmes e séries. O sistema exibe recomendações personalizadas. O usuário seleciona o conteúdo e o sistema começa a reprodução.
- **➡️Avaliar Conteúdo**  
  Após assistir ao conteúdo, o usuário avalia com estrelas ou comentários. O sistema armazena a avaliação. Com base nela, o sistema ajusta as futuras recomendações para o usuário.
- **➡️Gerenciar Conta**  
  O usuário acessa a página de configurações da conta. O sistema exibe opções de atualização, como e-mail ou senha. O usuário faz alterações, e o sistema salva as mudanças.
- **➡️Gerenciar Plano**  
  O usuário pode acessar a seção de planos e assinaturas. O sistema exibe os planos disponíveis e o valor. O usuário escolhe um plano, faz o pagamento e o sistema atualiza o status da assinatura.

#### **Equipe Desenvolvimento**
- **➡️Desenvolver Plataforma**  
  O desenvolvedor acessa o ambiente de desenvolvimento. O sistema solicita novos requisitos ou melhorias a serem feitas. O desenvolvedor implementa as mudanças e realiza o deploy para atualizar a plataforma.
- **➡️Criar Interface**  
  O designer acessa a ferramenta de design. O sistema exibe os templates das telas existentes. O designer cria novos designs ou ajustes e o sistema aplica as atualizações na interface.
- **➡️Garantir Segurança**  
  O especialista em segurança acessa os relatórios de vulnerabilidade do sistema. O sistema sugere correções baseadas nas análises. O especialista aplica patches de segurança e valida a proteção.

#### **Anunciantes**
- **➡️Comprar Anúncios**  
  O anunciante acessa a plataforma de anúncios. O sistema exibe os espaços publicitários disponíveis e preços. O anunciante seleciona os espaços e faz o pagamento. O sistema confirma a compra.
- **➡️Criar Campanhas**  
  O anunciante escolhe o tipo de campanha publicitária e define o público-alvo. O sistema solicita o material criativo, como vídeos ou banners. O anunciante envia os dados, e o sistema processa e ativa a campanha.
- **➡️Monitorar Performance**  
  O anunciante acessa o painel de desempenho de campanhas. O sistema exibe dados sobre visualizações, interações e conversões. O anunciante analisa e ajusta a campanha conforme necessário.

---

## **3. Caso de Uso Crítico Especificado**
📂[[Baixe o documento com a descrição completa do caso de uso] (https://github.com/user-attachments/files/18952071/Caso.de.Uso.Especificado.xlsx)](https://github.com/user-attachments/files/18952071/Caso.de.Uso.Especificado.xlsx)

---

## **4. Diagrama UML**
![Diagrama UML](https://github.com/user-attachments/assets/e4b66c7e-a631-4305-ab6b-ef2f30b255a9)