O que é o AWS CloudFormation:

O AWS CloudFormation é um serviço da AWS que facilita a modelagem, criação e configuração de recursos na nuvem.
Ele funciona como um repositório de templates, onde posso utilizar modelos prontos ou personalizados para automatizar todo o provisionamento e gerenciamento da infraestrutura.

Com o CloudFormation, posso criar templates que descrevem todos os recursos necessários — como instâncias EC2, bancos de dados RDS e buckets S3 — sem precisar configurar manualmente cada serviço.
Assim, posso focar no desenvolvimento e na gestão dos aplicativos, pois a infraestrutura já está provisionada e padronizada através do template.

Principais Benefícios:

 Automação;

Automatiza a criação, configuração e gerenciamento de recursos AWS, tornando a implantação rápida, confiável e repetível, reduzindo erros e aumentando a produtividade.

 Consistência e Padronização;

Permite criar modelos de pilhas (Stacks) que geram cópias idênticas da infraestrutura em diferentes ambientes, garantindo consistência e facilitando a manutenção.

 Economia de Custos;

Reutiliza templates existentes, reduzindo o custo de projetar e implementar novas infraestruturas e otimizando tempo e recursos.

 Segurança;

Garante que os recursos AWS sejam configurados com segurança, aplicando políticas e regras padronizadas, protegendo contra erros e ameaças.

Conceito de Template e Stack:

O template é o coração do AWS CloudFormation.
Ele é um arquivo de configuração, em YAML ou JSON, que define todos os recursos que serão criados na AWS.Quando esse template é executado, ele cria uma Stack, que é o conjunto de recursos definidos e gerenciados como uma unidade.
Se a Stack for excluída, todos os recursos associados também são removidos automaticamente.

Formatos para Criação de Modelos:

O AWS CloudFormation suporta dois formatos principais de templates: JSON e YAML.

 JSON;

Formato tradicional e originalmente suportado pelo CloudFormation;

Baseado em pares de chave e valor;

Bastante preciso, porém menos legível em grandes templates.

 YAML;

Formato mais limpo, legível e intuitivo;

Facilita a leitura e edição de templates grandes;

Amplamente utilizado por equipes DevOps e projetos modernos.

Conclusão:
Ambos os formatos são suportados, mas o YAML é o mais utilizado atualmente devido à sua simplicidade e clareza visual. É uma ferramenta essencial para quem deseja trabalhar com automação de infraestrutura na nuvem, permitindo criar ambientes padronizados, seguros e replicáveis.
Com ele, a infraestrutura passa a ser tratada como código versionável, otimizando o tempo de entrega e garantindo consistência em todos os projetos.
