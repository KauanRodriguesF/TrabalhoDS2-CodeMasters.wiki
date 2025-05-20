Diagrama UML

![image](https://github.com/user-attachments/assets/edd796f2-65bb-4666-bb3a-59a753d89327)


✅ GRASP aplicados e justificativas
Controlador (Controller)

LoginController recebe eventos da interface (LoginView) e coordena as ações.

📌 GRASP: Controller — centraliza o fluxo do caso de uso.

Especialista em Informação (Information Expert)

LoginDAO conhece o acesso aos dados do usuário.

Usuario conhece os dados da senha e como validá-la.

📌 GRASP: Expert — cada classe é responsável pela informação que possui.

Baixo Acoplamento (Low Coupling)

A interface (LoginView) só conhece o LoginController.

O LoginController delega ao LoginService que delega ao LoginDAO.

📌 GRASP: Low Coupling — evita dependências diretas entre camadas.

Alta Coesão (High Cohesion)

Cada classe tem responsabilidades específicas e bem definidas.

📌 GRASP: High Cohesion — melhora a manutenção e compreensão.

Polimorfismo (Polymorphism) (implícito)

Poderia ser usado se houvesse múltiplos tipos de autenticação.

Ex: AutenticadorGoogle, AutenticadorLocal, etc.

