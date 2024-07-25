<div align="center">

## RELATÓRIO DE IMPACTO À PROTEÇÃO DE DADOS PESSOAIS (RIPD) 

</div><br>

<div align="right">

São Paulo, 25 de julho de 2024

</div><br>

<br>

1. IDENTIFICAÇÃO DOS AGENTES DE TRATAMENTO E DO ENCARREGADO
 
Controlador: Plataforma de Telemedicina - Health&Med 
Operador(es): Equipe de desenvolvimento e manutenção da plataforma 
Encarregado: Lucas Gomes dos Santos 
E-mail do encarregado: lucas.santos@healthmed.com 
Telefone: (11) 1234-5678 

<br>

2. NECESSIDADE DE ELABORAR O RELATÓRIO 
 
##### Atendimento ao artigo 5º inciso II, artigo 10 parágrafo 3º, artigo 14, artigo 42, todos da Lei 13.907/2018 - Lei Geral de Proteção de Dados. 

<br>

3. DESCRIÇÃO DO TRATAMENTO 
 
Relativamente à natureza, escopo, contexto e finalidade do tratamento, a CONTROLADORA informa que, diante de sua atividade principal de telemedicina, esclarece que:  
 * Coleta e trata dados pessoais para validação de usuários (médicos e pacientes) e gestão de prontuários eletrônicos.
 * Os dados são tratados no interesse legítimo do controlador para validação de CPF, CRM e processamento de informações médicas. 
 * Os dados pessoais ficam armazenados na aplicação até que o usuário solicite a exclusão, conforme exigido pela legislação. 
 * Utiliza um módulo de autenticação (auth) que libera o acesso às APIs somente via tokens de autenticação seguros (JWT), garantindo que somente usuários autorizados possam acessar as funcionalidades. 
 * Integra com sistemas de pagamento de terceiros (por exemplo, Mercado Pago), mas não coleta ou armazena informações de pagamento, apenas o status da transação (pago ou rejeitado). 
 * Emprega um sistema de log robusto (Elastic Search) para garantir que todos os acessos e operações são rastreados, facilitando a auditoria e a detecção de atividades suspeitas. 


<br>

4. PARTES INTERESSADAS CONSULTADAS 
 
As partes interessadas consultadas para a estruturação deste relatório incluem: 
- Encarregado (DPO): Lucas Gomes dos Santos 
- Operadores: Equipe de desenvolvimento e manutenção 
- Aprovador: Douglas e Pedro 
- Especialistas em segurança e tecnologia da informação (TI) 
- Assessores jurídicos 
 
<br>

5. NECESSIDADE E PROPORCIONALIDADE 
 
##### O tratamento dos dados pessoais é indispensável para a validação de usuários e a gestão dos prontuários eletrônicos. Não há outra base legal possível para alcançar o mesmo propósito. Todos os dados coletados com essa finalidade são eliminados após solicitação do usuário ou conforme exigido pela legislação. 
 
<br>

6. IDENTIFICAÇÃO E AVALIAÇÃO DE RISCOS 
 
Probabilidade x Impacto dos riscos identificados na operação: 
1. Acesso não autorizado: Probabilidade (10) x Impacto (15) = Nível de risco (150) 
2. Perda de dados: Probabilidade (5) x Impacto (15) = Nível de risco (75) 
3. Retenção prolongada dos dados: Probabilidade (10) x Impacto (5) = Nível de risco (50) 
4. Vinculação indevida: Probabilidade (5) x Impacto (15) = Nível de risco (75) 
5. Falha ou erro de processamento: Probabilidade (5) x Impacto (15) = Nível de risco (75) 
 
<br>

7. MEDIDAS PARA TRATAR OS RISCOS 

Medidas de segurança adotadas: 
1. Controle de acesso lógico: Implementação de autenticação multifator (MFA) para acesso aos sistemas médicos e prontuários eletrônicos. 
2. Criptografia de dados sensíveis: Utilização de algoritmos de criptografia avançados (como AES-256) para proteger os dados de CPF, CRM, senhas e informações do prontuário eletrônico.  
3. Monitoramento e logs: Implementação de um sistema de log (Elastic Search) para monitorar e registrar todos os acessos e operações, garantindo a rastreabilidade e a integridade dos dados. 
4. Integração com sistemas de terceiros: As integrações de pagamento são feitas de forma segura, sem coleta ou armazenamento de informações sensíveis de pagamento, apenas o status da transação é registrado. 
 
<br>

8. APROVAÇÃO 
 
Este relatório foi aprovado pelas seguintes pessoas:
- Lucas Gomes dos Santos (Encarregado) 
- Douglas Eduardo de Alcântara Lourenço (Aprovador) 
- Pedro Quessada (Aprovador) 
 
<br><br>

As assinaturas de todos os envolvidos serão coletadas para formalizar a aprovação deste relatório.