# Portfólio e cases

Projetos de negócio com dados reais permanecem privados. Esta página apresenta apenas o problema, a solução, as funcionalidades e os aprendizados, sem expor código, pessoas, valores, placas, documentos ou informações internas.

## Case 1 — Sistema de gestão para transportadora

**Status:** projeto privado em evolução  
**Áreas:** gestão administrativa/financeira, operações, frota, automação e sistemas web

### Problema

Uma operação de transporte precisava sair de controles espalhados e registros manuais para uma visão única de rotas, motoristas, veículos, combustível, custos, produção e pagamentos. Também era necessário separar o que cada perfil poderia ver: a equipe operacional precisava trabalhar sem acessar receita, lucro ou saldos da empresa.

### Solução construída

- Sistema web com perfis de Administrador Master, Administrador, Operacional e Motorista
- Lançamento e acompanhamento de rotas por operação
- Cadastro de motoristas e veículos, incluindo contratos de locação
- Controle de combustível e consumo
- Folha, garantias, descontos e relatórios filtrados por perfil
- Portal do motorista com início/fim de jornada, quilometragem, avarias e cinco fotos guiadas do veículo
- Leitura local de cupons de combustível, com sugestão de campos e conferência manual
- Histórico/auditoria de alterações e regras de acesso aplicadas no servidor

### Decisões importantes

- **Privacidade por perfil:** quem lança a operação não recebe dados de receita e resultado.
- **Conferência humana:** a leitura do cupom apenas sugere valores; o motorista confirma antes de salvar.
- **Custo previsível:** a leitura de cupons foi desenhada para rodar localmente, sem custo de IA por documento.
- **Uso em campo:** o portal prioriza registro rápido, fotos obrigatórias e rascunho local.

### O que este case demonstra

- Tradução de uma rotina operacional real em regras de sistema
- Organização financeira e operacional com controle de acesso
- Desenho de fluxo para usuários administrativos e equipes em campo
- Automação com responsabilidade sobre dados sensíveis

> Capturas de tela públicas devem usar somente dados fictícios de demonstração.

---

## Como futuros projetos serão apresentados

Cada novo case seguirá a mesma estrutura:

1. **Problema do negócio** — o que estava desorganizado, manual ou sem visibilidade.
2. **Solução** — sistema, automação ou rotina criada.
3. **Funcionalidades principais** — apenas o que pode ser mostrado com segurança.
4. **Decisões e cuidados** — privacidade, custo, facilidade de uso e conferência humana.
5. **Resultado** — somente números autorizados e comprováveis; sem métricas inventadas.
6. **Demonstração** — capturas com dados fictícios ou ambiente de demonstração separado.

## Regras de privacidade do portfólio

- Código de clientes e operações reais: **privado**
- Nomes de funcionários, placas, documentos, valores e saldos: **não publicar**
- Capturas: somente com dados fictícios
- Resultados: publicar apenas com autorização e fonte verificável
- Repositórios públicos: estudos, ferramentas genéricas e demonstrações sanitizadas

## Contato

- LinkedIn: [linkedin.com/in/alysonrdev](https://www.linkedin.com/in/alysonrdev/)
- E-mail: [alyson.rdev@gmail.com](mailto:alyson.rdev@gmail.com)
