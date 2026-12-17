# Custos

> Atualizado em 17/12/2026 · SaaS de gestão para lojas de aluguel de vestidos
> Versão do documento: 1.2.0

Na fase piloto, com uma loja, a v1 custa cerca de **R$ 3,36 por mês (R$ 40 por ano)**: R$ 40 por ano do domínio, quando ele for registrado, e alguns centavos de armazenamento dos pacotes de deploy na AWS. Todo o resto cabe nos planos gratuitos com folga. O primeiro custo relevante é o banco de dados, quando o sistema crescer para algumas lojas. Este documento cobre só a infraestrutura; o tempo de desenvolvimento não entra.

Mudanças da versão 1.2.0: a API (Lambda) e o banco (Neon) saem de São Paulo e vão para a Virgínia do Norte (`us-east-1`), conforme o ADR-016. Os valores foram mantidos: as franquias gratuitas são as mesmas em todas as regiões e o Neon cobra o mesmo preço em todas elas. O S3 em `us-east-1` é mais barato que em São Paulo, então os R$ 0,03 de pacotes de deploy passam a ser uma estimativa um pouco acima do real.

Mudanças da versão 1.1.0: a API saiu do Google Cloud Run e foi para o AWS Lambda em São Paulo (ADR-016). Com isso, o tráfego da API para o Brasil, que o Google cobrava, passou a ser gratuito, e o Artifact Registry deixou de existir.

## Sumário

1. [Premissas](#1-premissas)
2. [Custo da fase piloto](#2-custo-da-fase-piloto)
3. [Projeção com mais lojas](#3-projeção-com-mais-lojas)
4. [Pontos de atenção](#4-pontos-de-atenção)
5. [Fontes](#5-fontes)

---

## 1. Premissas

Os cálculos são estimativas a partir do porte da loja piloto; os valores reais só aparecem com o sistema em uso.

| Item | Premissa |
| --- | --- |
| Lojas | 1 (loja piloto) |
| Usuários | 1 a 3 |
| Acervo | 300 itens, cerca de 350 peças |
| Fotos | 3 por item, cerca de 300 KB cada (WebP, até 1.600 px) |
| Uso | Loja aberta 10 horas por dia, 26 dias por mês |
| Requisições à API | 30.000 por mês (cerca de 1.150 por dia de uso) |
| Lambda | 512 MB de memória, arquitetura arm64, 200 ms por requisição |
| Inicializações a frio | 30 por dia, de 2 segundos cada, cobradas desde agosto de 2025 |
| Tamanho médio de resposta da API | 10 KB |
| Pacote de deploy | Cerca de 1,5 MB por versão, 100 deploys por mês |
| Banco ativo | 8 horas por dia, no tamanho mínimo (0,25 CU) |
| Backup | 1 por dia, cerca de 10 MB, guardado por 30 dias |
| Câmbio | US$ 1 = R$ 5,46 (cotação de 04/11/2026) |

---

## 2. Custo da fase piloto

Com uma loja, o total é de **R$ 3,36 por mês**: o domínio e R$ 0,03 de armazenamento dos pacotes de deploy no S3, que não tem franquia permanente. Enquanto a conta da AWS tiver os créditos de boas-vindas (até US$ 200), nem esses centavos são cobrados.

| Serviço | Uso estimado no mês | Limite gratuito | Uso do limite | Custo por mês |
| --- | --- | --- | --- | --- |
| Lambda — requisições | 30.000 | 1 milhão, permanente | 3% | R$ 0,00 |
| Lambda — processamento | 3.900 GB-s (30.000 × 0,2 s × 0,5 GB + 900 inicializações × 2 s × 0,5 GB) | 400.000 GB-s, permanente | 1% | R$ 0,00 |
| AWS — saída de dados para a internet | 0,3 GB (30.000 × 10 KB) | 100 GB, permanente | 0,3% | R$ 0,00 |
| Parameter Store (segredos) | Cerca de 6 parâmetros, lidos a cada inicialização | Nível padrão gratuito | — | R$ 0,00 |
| KMS (leitura dos segredos criptografados) | Cerca de 900 leituras | 20.000 requisições, permanente | 4,5% | R$ 0,00 |
| CloudWatch Logs | Cerca de 0,1 GB, guardados por 30 dias | 5 GB, permanente | 2% | R$ 0,00 |
| S3 — pacotes de deploy do CDK | Cerca de 0,15 GB | Sem franquia permanente | — | R$ 0,03 |
| Neon — processamento | 60 CU-h (0,25 CU × 8 h × 30 dias) | 100 CU-h | 60% | R$ 0,00 |
| Neon — armazenamento | Menos de 0,1 GB | 1 GB | Menos de 10% | R$ 0,00 |
| R2 — armazenamento | 0,6 GB (270 MB de fotos + 300 MB de backups) | 10 GB | 6% | R$ 0,00 |
| R2 — operações | Cerca de 1.000 gravações e 20.000 leituras | 1 milhão de gravações e 10 milhões de leituras | Menos de 1% | R$ 0,00 |
| Cloudflare Pages | Site estático do frontend | Uso comercial e banda sem custo | — | R$ 0,00 |
| Cloudflare Pages Functions (proxy `/api`) | Cerca de 1.150 requisições por dia de uso | 100.000 por dia | 1% | R$ 0,00 |
| GitHub Actions | 530 min (100 execuções × 5 min + 30 backups × 1 min), se o repositório for privado | 2.000 min | 27% | R$ 0,00 |
| Sentry | Erros do frontend e do backend | 5.000 erros | — | R$ 0,00 |
| Resend | E-mails de confirmação (RF-09) | 3.000 e-mails | Menos de 1% | R$ 0,00 |
| Domínio .com.br | R$ 40 por ano, no Registro.br, a partir do registro | — | — | R$ 3,33 |
| **Total** | | | | **R$ 3,36** |

No ano, são cerca de R$ 40: o domínio, pago de uma vez, e alguns centavos de S3. Antes de o domínio ser registrado, o custo é praticamente zero.

---

## 3. Projeção com mais lojas

O banco continua sendo o primeiro limite gratuito a estourar e responde por mais de 95% do custo a partir de 10 lojas. A API no Lambda continua gratuita até 30 lojas. O custo por loja cai com a escala: R$ 10,85 por mês com 10 lojas e R$ 8,31 com 30.

Premissas: cada loja usa o sistema como a piloto. Com 10 lojas, o banco precisa de 0,5 CU por 12 horas ao dia; com 30, de 1 CU por 14 horas ao dia, já no plano pago do Neon (US$ 0,106 por CU-hora e US$ 0,35 por GB-mês). O Neon cobra o mesmo preço em todas as regiões.

| Serviço | 1 loja | 10 lojas | 30 lojas |
| --- | --- | --- | --- |
| Lambda (requisições e processamento) | R$ 0,00 | R$ 0,00 | R$ 0,00 |
| AWS — saída de dados | R$ 0,00 | R$ 0,00 | R$ 0,00 |
| S3 — pacotes de deploy | R$ 0,03 | R$ 0,03 | R$ 0,03 |
| Neon (processamento e armazenamento) | R$ 0,00 | R$ 105,16 | R$ 245,97 |
| Cloudflare R2 | R$ 0,00 | R$ 0,00 | R$ 0,05 |
| Cloudflare Pages e Pages Functions | R$ 0,00 | R$ 0,00 | R$ 0,00 |
| Domínio | R$ 3,33 | R$ 3,33 | R$ 3,33 |
| **Total por mês** | **R$ 3,36** | **R$ 108,52** | **R$ 249,38** |
| Custo por loja | R$ 3,36 | R$ 10,85 | R$ 8,31 |

Uso dos limites gratuitos com 30 lojas:

| Limite | Uso com 30 lojas | Quando estoura |
| --- | --- | --- |
| Lambda — 1 milhão de requisições | 900.000 (90%) | Perto de 33 lojas. Acima disso, cada milhão de requisições custa centavos de dólar. |
| Lambda — 400.000 GB-s | Cerca de 95.000 (24%) | Perto de 100 lojas. |
| AWS — 100 GB de saída | Cerca de 9 GB (9%) | Bem acima de 100 lojas. |
| Pages Functions — 100.000 requisições por dia | Cerca de 34.500 (35%) | Perto de 85 lojas. Acima disso, o plano pago do Workers custa US$ 5 por mês. |

Cálculo do banco:

- 10 lojas: 180 CU-h (0,5 × 12 × 30) × US$ 0,106 + 0,5 GB × US$ 0,35 = US$ 19,26
- 30 lojas: 420 CU-h (1 × 14 × 30) × US$ 0,106 + 1,5 GB × US$ 0,35 = US$ 45,05

O plano gratuito do Neon cobre até 100 CU-h por mês, o que equivale a cerca de 13 horas de banco ativo por dia no tamanho mínimo. A saída do plano gratuito deve acontecer entre 3 e 10 lojas, conforme os horários de uso se espalharem pelo dia. Com 30 lojas, o Sentry e o GitHub Actions também podem passar dos limites gratuitos; eles não entram na tabela.

---

## 4. Pontos de atenção

- **A restrição R-07 é cumprida.** Fora o domínio, o único custo são centavos de S3, cobertos pelos créditos enquanto eles durarem.
- **A conta da AWS precisa ir para o plano pago antes de 6 meses.** Contas criadas a partir de 15/07/2025 começam no plano gratuito, que termina em 6 meses ou quando os créditos acabam, o que vier primeiro. Depois disso, a conta fica fechada até ser migrada. Migrar para o plano pago não gera cobrança por si só: as franquias permanentes continuam valendo, e os créditos que sobrarem podem ser usados até 12 meses após a criação da conta.
- **Alerta de orçamento obrigatório (RNF-28).** Configure no AWS Budgets um orçamento de US$ 1 por mês, com aviso por e-mail assim que houver qualquer gasto real, e ative os alertas de uso da franquia gratuita.
- **A Function URL é pública.** A API recusa chamadas que não vêm do proxy (ADR-016), mas cada chamada recusada ainda conta como requisição do Lambda. Um ataque de volume custaria centavos de dólar por milhão de requisições, e o alerta de orçamento avisaria.
- **Região e latência.** A API e o banco ficam na Virgínia do Norte (`us-east-1`), que tem os menores preços do Lambda acima das franquias. Como os dois estão na mesma região, as consultas ao banco são rápidas; só a chamada do navegador à API percorre a distância até o Brasil, cerca de 100 a 150 ms a mais por requisição, dentro da meta do RNF-10 (ADR-016).

Ações para manter o custo baixo:

1. Limitar o tamanho máximo do banco no Neon a 0,25 CU enquanto houver uma só loja.
2. Guardar os logs do CloudWatch por 30 dias, não para sempre (o padrão da AWS).
3. Limpar os pacotes de deploy antigos do bucket do CDK no S3.
4. Servir as fotos direto do R2, que não cobra tráfego de saída, sem passar pela API.
5. Ativar compressão (gzip ou brotli) nas respostas da API, para respostas mais rápidas no celular.
6. Acompanhar no console do Neon, todo mês, quantas CU-horas foram usadas. É o primeiro limite que vai estourar.

---

## 5. Fontes

Preços consultados em 04/11/2026 e, para a AWS, em 12/11/2026.

- [Planos do Neon](https://neon.com/docs/introduction/plans): plano gratuito com 100 CU-h e 1 GB por projeto; plano Launch a US$ 0,106 por CU-hora e US$ 0,35 por GB-mês.
- [Preços do AWS Lambda](https://aws.amazon.com/lambda/pricing/): franquia de 1 milhão de requisições e 400.000 GB-s por mês; transferência para fora da região cobrada pelas tarifas de transferência de dados.
- [Cobrança da fase de inicialização do Lambda](https://aws.amazon.com/blogs/compute/aws-lambda-standardizes-billing-for-init-phase): desde 01/08/2025, o tempo de inicialização é cobrado.
- [Novo plano gratuito da AWS](https://aws.amazon.com/blogs/aws/aws-free-tier-update-new-customers-can-get-started-and-explore-aws-with-up-to-200-in-credits): até US$ 200 em créditos; o plano gratuito termina em 6 meses ou quando os créditos acabam; os créditos podem ser usados até 12 meses após a criação da conta, depois de migrar para o plano pago.
- [Franquia de transferência de dados da AWS](https://aws.amazon.com/blogs/aws/aws-free-tier-data-transfer-expansion-100-gb-from-regions-and-1-tb-from-amazon-cloudfront-per-month/): 100 GB por mês de saída para a internet, somando todas as regiões.
- [Preços do Systems Manager](https://aws.amazon.com/systems-manager/pricing/): parâmetros do nível padrão sem custo.
- [Preços do CloudWatch](https://aws.amazon.com/cloudwatch/pricing/): 5 GB de logs por mês no nível gratuito.
- [Preços do Cloudflare R2](https://developers.cloudflare.com/r2/pricing/index.md): 10 GB, 1 milhão de gravações e 10 milhões de leituras grátis; US$ 0,015 por GB-mês acima disso; saída gratuita.
- [Limites do Cloudflare Pages](https://developers.cloudflare.com/pages/platform/limits): plano gratuito sem proibição de uso comercial.
- [Preços do Cloudflare Workers](https://developers.cloudflare.com/workers/platform/pricing/): 100.000 requisições por dia no plano gratuito, que valem também para as Pages Functions; plano pago a partir de US$ 5 por mês.
- [Plano gratuito do GitHub Actions](https://cicdcalculator.com/github-actions-free-tier): 2.000 minutos por mês em repositórios privados; ilimitado em públicos.
- [Plano gratuito do Sentry](https://costbench.com/software/developer-tools/sentry/free-plan/): 5.000 erros por mês.
- [Preços do Resend](https://resend.com/pricing.md): 3.000 e-mails por mês grátis.
- [Preço do domínio .com.br](https://www.homehost.com.br/blog/dominio/registro-de-dominio-br/): R$ 40 por ano no Registro.br.
- [Cotação do dólar](https://www.meelion.com/indicadores-financeiros/dolar-hoje/): R$ 5,46 em 04/11/2026.
