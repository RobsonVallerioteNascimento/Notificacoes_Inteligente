# Notifica-es_Inteligente
Um sistema capaz de enviar notificações por diferentes canais (E-mail, SMS e WhatsApp).

Padrões Utilizados
Padrão	Aplicação
Singleton	Gerenciador de configurações
Strategy	Escolha do canal de envio
Factory Method	Criação dos serviços de notificação
Observer	Avisar usuários sobre eventos
Chain of Responsibility	Validação da mensagem antes do envio
________________________________________
Estrutura do Projeto
src
├── singleton
│   └── ConfigManager.java
│
├── strategy
│   ├── NotificationStrategy.java
│   ├── EmailStrategy.java
│   ├── SmsStrategy.java
│   └── WhatsAppStrategy.java
│
├── factory
│   └── NotificationFactory.java
│
├── observer
│   ├── Observer.java
│   ├── User.java
│   └── EventManager.java
│
├── chain
│   ├── ValidationHandler.java
│   ├── EmptyMessageValidator.java
│   └── LengthValidator.java
│
└── Main.java
