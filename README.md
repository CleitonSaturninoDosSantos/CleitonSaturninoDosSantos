![Cleiton Saturnino • Cloud Support, AWS e Infraestrutura](header.svg)

# Cleiton Saturnino dos Santos

**Cloud Support · Suporte técnico N1 · Infraestrutura de TI**  
Bahia, Brasil

Comecei no suporte técnico investigando chamados e documentando soluções. Depois, na área comercial, aprendi a acompanhar o que acontece entre o primeiro contato de um cliente e o retorno da equipe. Hoje junto essas experiências para investigar problemas que atravessam mais de um sistema.

Um exemplo vem da minha experiência com automação imobiliária. Se um corretor diz que o aviso de um novo contato não chegou, primeiro procuro o cadastro no CRM. Se encontro o registro, já sei onde concentrar a investigação. Confiro a execução do fluxo e o retorno do serviço de e-mail.

Sou **AWS Certified Cloud Practitioner**, concluí as 300 horas do **AWS re/Start** na Escola da Nuvem e curso **Análise e Desenvolvimento de Sistemas** na UNINTER. Busco oportunidades em suporte e infraestrutura com foco em AWS.

[Meu portfólio](https://cleitonsaturninodossantos.github.io/) · [LinkedIn](https://www.linkedin.com/in/cleitonsaturnino/) · [E-mail](mailto:cleitonsaturninosantos@outlook.com)

## Cloud e suporte

### [AWS Cloud Labs](https://github.com/CleitonSaturninoDosSantos/aws-cloud-labs)

No laboratório orientado do Cloud Trilhas, configurei uma aplicação web na região de Ohio. Distribuí as instâncias EC2 em duas zonas de disponibilidade, configurei o balanceador, o Auto Scaling e o monitoramento no CloudWatch.

Para mostrar como investigo uma falha intermitente, preparei um exemplo em Python. Nas rodadas 2 e 3, um servidor devolve o mesmo erro 503. Na terceira, ele sai da seleção. O histórico das verificações explica a diferença.

[Simulação no navegador](https://cleitonsaturninodossantos.github.io/#aws) · [Código em Python](https://github.com/CleitonSaturninoDosSantos/aws-cloud-labs/blob/main/lab.py) · [Modelo CloudFormation](https://github.com/CleitonSaturninoDosSantos/aws-cloud-labs/blob/main/infra/ohio.json) · [Testes](https://github.com/CleitonSaturninoDosSantos/aws-cloud-labs/actions/workflows/verify.yml)

### [Portal de matrículas na AWS](https://github.com/CleitonSaturninoDosSantos/aws-enrollment-platform)

No TCC da Escola da Nuvem, fiquei responsável por apresentar o problema de negócio da Escola Tech Protagon. Analisei o que a escola poderia perder se o formulário travasse justamente na hora de confirmar a matrícula. Com a equipe Kadmus, participei da proposta de arquitetura com duas zonas, EC2 Auto Scaling de 2 a 6 instâncias e RDS MySQL Multi-AZ.

[Minha parte no TCC](https://github.com/CleitonSaturninoDosSantos/aws-enrollment-platform#o-que-apresentei) · [Arquitetura proposta](https://github.com/CleitonSaturninoDosSantos/aws-enrollment-platform/blob/main/docs/architecture.md) · [Simulação de capacidade](https://cleitonsaturninodossantos.github.io/#kadmus)

## Automação e sistemas

### [INPLANTA AI SDR](https://github.com/CleitonSaturninoDosSantos/inplanta-ai-sdr)

Para a equipe comercial da INPLANTA Imóveis, em Belo Horizonte, configurei dois caminhos dos anúncios do Meta Ads até a mesma base no Airtable. Integrei Google Sheets e Tally ao Activepieces e usei JavaScript para padronizar os campos. A captação está configurada. O assistente de qualificação pelo WhatsApp continua em desenvolvimento.

[Exemplo de cadastro e atualização](https://github.com/CleitonSaturninoDosSantos/inplanta-ai-sdr/blob/main/exemplos/central.cjs) · [Simulação do atendimento](https://cleitonsaturninodossantos.github.io/#inplanta)

### [CRM de Carreira](https://github.com/CleitonSaturninoDosSantos/career-crm-automation)

Adaptei o acompanhamento de vendas à minha busca por emprego. Organizei vagas e candidaturas em tabelas diferentes no Airtable, usei Google Sheets para os controles e incluí o Outlook no acompanhamento. Assim consigo distinguir uma oportunidade que salvei de uma candidatura que já enviei.

[Meu fluxo de trabalho](https://github.com/CleitonSaturninoDosSantos/career-crm-automation/blob/main/docs/architecture.md) · [Exemplo de uma vaga repetida](https://cleitonsaturninodossantos.github.io/#crm)

### [CRM Kadmus SaaS](https://github.com/CleitonSaturninoDosSantos/kadmus-crm-saas)

Desenhei um CRM para equipes comerciais de empresas diferentes. Usei dois contatos com o mesmo número para explicar como eu separaria as carteiras. No estudo de arquitetura, propus uma interface em JavaScript e uma API REST em Java com Spring Boot e JWT. A demonstração usa dados fictícios.

[Regras de acesso que defini](https://github.com/CleitonSaturninoDosSantos/kadmus-crm-saas/blob/main/docs/architecture.md) · [Exemplo do contato 42](https://cleitonsaturninodossantos.github.io/#saas)

## Meu portfólio por dentro

Publiquei os cinco exemplos em português e inglês no GitHub Pages. Usei HTML, CSS, JavaScript, SVG e WebGL para a apresentação e incluí controles de movimento. Verifico os cenários com Node.js e testo a navegação com Playwright no GitHub Actions.

[Código do portfólio](https://github.com/CleitonSaturninoDosSantos/cleitonsaturninodossantos.github.io) · [Testes de navegador](https://github.com/CleitonSaturninoDosSantos/cleitonsaturninodossantos.github.io/actions/workflows/check.yml)

<details>
<summary><strong>English</strong></summary>

### About me

I started in IT support, troubleshooting incidents and documenting solutions. In sales operations, I learned to trace a customer's journey across several systems. I am now looking for cloud support and infrastructure opportunities in Brazil.

I hold the AWS Certified Cloud Practitioner certification, completed AWS re/Start at Escola da Nuvem and study Systems Analysis and Development at UNINTER.

- In [AWS Cloud Labs](https://cleitonsaturninodossantos.github.io/?lang=en#aws), I show how I investigate a failed health check.
- For my [team capstone](https://cleitonsaturninodossantos.github.io/?lang=en#kadmus), I presented the enrollment problem and helped design the AWS architecture.
- At [INPLANTA](https://cleitonsaturninodossantos.github.io/?lang=en#inplanta), I configured two paths for capturing leads and designed a qualification flow.
- In my [Career CRM](https://cleitonsaturninodossantos.github.io/?lang=en#crm), I track job openings and applications separately.
- In the [Kadmus CRM design](https://cleitonsaturninodossantos.github.io/?lang=en#saas), I illustrate how I would isolate customer records across organizations.

[Interactive portfolio](https://cleitonsaturninodossantos.github.io/?lang=en) · [LinkedIn](https://www.linkedin.com/in/cleitonsaturnino/)

</details>
