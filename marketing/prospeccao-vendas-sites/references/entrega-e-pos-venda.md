# Entrega, hospedagem e pós-venda

## Sumário
- Hospedagem
- Domínio: sempre no nome do cliente
- Documentação de entrega
- SEO e presença no Google e nas IAs
- Métricas e comportamento do visitante
- Rotina de acompanhamento
- Manutenção e escopo
- Fidelização e cross-sell
- Entregue mais do que foi pedido
- Riscos e cuidados

Informações de ferramentas e planos abaixo foram citadas numa live de novembro de 2026. **Confirme preços, limites e termos de uso vigentes** antes de decidir.

## Hospedagem

Para sites estáticos e landing pages, é possível ter **custo de hospedagem zero**, e a mensalidade que você cobra vira margem.

Opções citadas:

- **Vercel**: plano gratuito generoso (um dos palestrantes tem cerca de 40 projetos sem chegar na metade do limite). Há restrições para uso comercial e para lojas; leia os termos e considere um plano pago para sites de clientes.
- **Cloudflare Pages**: hospeda sites estáticos gratuitamente; segundo os palestrantes, cerca de 100 sites por conta. Boa opção para as landing pages que você vende.
- **VPS gratuita da Oracle**: cabem muitos sites, sem custo.
- **VPS pagas**: Hostinger, e a Guara Cloud (plataforma visual, ligada ao GitHub, com servidores no Brasil, boa para quem não quer lidar com terminal). A Contabo é barata, mas os servidores ficam fora do Brasil, o que deixa sistemas mais lentos para o usuário brasileiro.
- Netlify: um dos palestrantes não recomenda, por preferência própria; avalie você.

Na aula de 22/08/2026: um dos palestrantes usa **Vercel como padrão** em todos os projetos e cobra do cliente uma mensalidade para manter o site no ar e dar manutenção (é a recorrência do negócio). Outro usa **Cloudflare Pages + Workers**, que aguenta bem landing pages e sites institucionais, e VPS para clientes que querem hospedagem dedicada. GitHub Pages e Heroku foram citados com ressalvas de experiência.

Servidor no Brasil melhora a velocidade para o público local, então considere isso para sistemas e sites com muito acesso.

## Domínio: sempre no nome do cliente

**O domínio fica SEMPRE no CPF/CNPJ do cliente.** Nunca acumule domínios de clientes no seu nome: se acontecer qualquer coisa com o site, inclusive questão judicial, a responsabilidade recai sobre você, e o cliente fica refém de você para mexer no que é dele.

- Oriente o cliente a comprar no **Registro.br** (cerca de R$ 40, interface mais rudimentar) ou na **Hostinger** (mais amigável para leigo). Confira preço e condições atuais.
- **Cliente que já tem domínio:** situação comum e sem drama. Duas saídas: pedir acesso ao painel, ou marcar uma **call de cerca de 30 minutos** em que você passa os registros DNS para ele preencher do lado dele.
- Um dos palestrantes disse nunca ter encontrado resistência. O argumento é simples: o domínio é um ativo da própria empresa; se ela quer o site naquele domínio, precisa dar o acesso ou preencher o DNS. Se recusar, a alternativa honesta é escolher outro domínio.
- Nunca peça nem guarde a senha do cliente além do necessário; prefira acesso delegado ou o DNS feito por ele, e remova o acesso ao terminar.

Script para a solicitação:

> Vamos marcar uma call de uns 30 minutos: eu te passo os registros DNS para você preencher aí do seu lado e já deixamos tudo apontado.

## Documentação de entrega

Entregue sempre uma **documentação básica**, mesmo que o cliente não peça (especialmente em projetos que vieram de parceria): o que foi feito em cada parte do site, o que foi pensado para o cliente, onde está hospedado, quem é o dono do domínio e o que a manutenção inclui. Reduz suporte desnecessário, protege você em disputas e reforça a imagem profissional.

## SEO e presença no Google e nas IAs

Posicionar o site leva tempo; avise o cliente de que não é imediato.

- Cadastre o site no **Google Search Console** e no **Google Analytics** para ter números e métricas.
- Tenha **sitemap** e **várias páginas indexadas**, não uma página única cheia de texto.
- Crie **páginas por segmento ou serviço**, para o Google indexar cada uma e para você mostrar o site certo para cada tipo de lead.
- Inclua **perguntas e respostas** (FAQ) no site, o tipo de conteúdo que o Google costuma usar para responder buscas.
- Mantenha o **Google Meu Negócio** ativo; ele e o site trabalham juntos.
- Estruture o site para ser encontrado também por **IAs** (ChatGPT, modo IA do Google): informações claras, página bem estruturada, SEO configurado. Quando alguém pergunta "indique [nicho] em [cidade]", quem tem site bem posicionado tende a ser citado.

## Métricas e comportamento do visitante

Ferramentas como **Microsoft Clarity**, **PostHog** e similares gravam a sessão do visitante (cliques, rolagem, onde saiu). Use para descobrir o que funciona:

- Se de 100 visitantes só 50 chegam ao meio da página e a informação mais importante está no fim, mova-a para cima.
- Compare onde as pessoas clicam e onde desistem, e ajuste o layout com base nisso.

Mostrar esses dados ao cliente comprova valor e justifica a manutenção.

## Rotina de acompanhamento

- Use a IA para agendar uma rotina (por exemplo, a cada 15 dias): atualizar os números do site e fazer um check-up do que dá para melhorar.
- Registre o que mudou desde a última medição e leve ao cliente como relatório curto.

## Manutenção e escopo

- Defina por contrato o que entra na mensalidade: edições simples (texto, foto, seção), hospedagem e pequenos ajustes.
- Mudança de site inteiro vira novo orçamento.
- Alternativa: cobrar por chamada, quando houver necessidade.
- Pós-venda é também prospecção: cliente satisfeito indica, e abre espaço para upsell (agendamento, social media, tráfego pago, novas páginas). Ver `nichos-e-ofertas.md`.

## Fidelização e cross-sell

A mensagem mais forte de Luis nessa parte: **às vezes você não precisa de 10 clientes no mês, precisa de um bom cliente.** Fechar três clientes novos dá muito mais trabalho do que vender três projetos para um cliente que já confia em você, sobretudo em ticket alto, em que o ciclo de venda é de 20 a 30 dias de construção de relacionamento.

Cases apresentados na aula:

| Cliente | O que foi vendido |
|---|---|
| Infoprodutora | E-commerce, editor de slides, criador de slides com IA e área de comunidade: cerca de 5 projetos em um só cliente. |
| Empresa grande, via agência parceira | Site institucional, portal do cliente e catálogo de produtos integrado a sistema: 3 projetos. |
| Grandes empresas em geral (exemplo ilustrativo) | Cada campanha pede uma página; uma mesma empresa pode ter 15 a 20 sites. |
| Escola de educação infantil | Site + sistema de matrícula, R$ 3.200, escola onde o vendedor estudou na infância. |

## Entregue mais do que foi pedido

Bianca chama isso de "vestir a camisa do negócio do cliente". Exemplo: numa página para uma personal trainer, ela percebeu que a profissional mandava um formulário manualmente a cada lead que chegava no WhatsApp. Solução: embutir o formulário no próprio site, o lead já chega respondido e a cadência de venda encurta. Esse tipo de surpresa gera indicação. Sempre combine antes o que entra no escopo, para a "surpresa" não virar escopo infinito.

Depois de uma semana de uso, pergunte como está a adaptação e peça indicação (ver `parcerias-e-indicacoes.md`).

## Riscos e cuidados

- **Parceria com influenciador não é garantia.** Não avalie por número de seguidores: 200 mil seguidores adolescentes não geram cliente para o seu serviço. Pelo princípio de Pareto, só cerca de 20% do público traz retorno real. Antes de permutar divulgação, verifique se o público agrega.
- **Cliente-problema.** Um palestrante relatou um cliente avulso com histórico de conflito na internet que gerou volume absurdo de suporte, e-mails e ameaças judiciais. Nem toda receita compensa: avalie o perfil antes de aceitar e feche contrato com escopo e canal de suporte definidos.
- **Compromisso com o projeto aceito.** Mesmo que fique chato, maçante ou mal pago, depois de aceitar você vai até o fim e entrega o melhor resultado possível. Por isso defina bem o escopo e o preço antes de aceitar.
- **Sistemas exigem responsabilidade extra:** segurança, LGPD, backup e manutenção. Só venda o que você consegue sustentar (ou repassar com responsabilidade).
