
# Resumo do curso da DIO - Tipos de Serviço de Nuvem

Este repositório contém um resumo dos tópicos aprendidos no módulo Tipos de Serviço de Nuvem Microsoft Azure da Digital Innovation One.

## Tópicos aprendidos
- Os tipos comuns de serviços na Azure são IaaS, PaaS e SaaS.
    - IaaS: Infraestrutura como serviço refere-se ao cloud provider fornecer o hardware base para que, sobre ele, o usuário gerencie o sistema operacional e as aplicações.
    - PaaS: Plataforma como serviço refere-se ao cloud provider fornecer a plataforma para que o usuário gerencie a aplicação desejada, sem se preocupar com o gerenciamento a nível de sistema operacional.
    - SaaS: Software como serviço refere-se a uma aplicação já pronta, ofertada para usuários por meio de assinatura, onde toda a infraestrutura para essa aplicação rodar fica a cargo da empresa contratada, restando ao usuário final apenas realizar as configurações e personalizações desejadas.
- Modelo de Responsabilidade Compartilhada.
    - Esse tópico especifica o nível de gerenciamento necessário entre usuário final e cloud provider ao lidar com IaaS, PaaS ou SaaS.
        - On-premise: Usuário deve realizar o gerenciamento total.
        - IaaS: Somente a infraestrutura é responsabilidade do cloud provider.
        - PaaS: Infraestrutura e sistema operacional são responsabilidades do cloud provider.
        - SaaS: Infraestrutura, sistema operacional e gerenciamento da aplicação rodando são responsabilidades do cloud provider.
    - A escala de responsabilidade do usuário pode ser descrita por: On-premise > IaaS > PaaS > SaaS. Quanto mais à esquerda nessa escala, maior a responsabilidade do usuário final pelo gerenciamento. 
    - Para uma visualização melhor, verifique a imagem: [Diagrama de responsabilidade entre usuário e a Microsoft, de acordo com o tipo de implantação da pilha](images/shared-responsibility.svg)
    Fonte: https://learn.microsoft.com/pt-br/azure/security/fundamentals/shared-responsibility

