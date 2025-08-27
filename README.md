# Projeto Mini Mundo — Rota Saúde

Este projeto foi desenvolvido como parte da disciplina de Fundamentos de Banco de Dados (Curso de ADS). O objetivo é modelar um sistema de apoio ao transporte e atendimento de pessoas com autismo, garantindo acesso ao SUS e acompanhamento especializado.

## Integrantes
- Eduardo Costa
- Miguel Cavalcanti
- Rodrigo Santos

## Objetivo
O sistema proposto permite:
- Cadastramento de clientes (pessoas com autismo);
- Registro de representantes legais e acompanhantes;
- Cadastro de motoristas, auxiliares de suporte e veículos;
- Cadastro de profissionais de saúde e hospitais associados;
- Avaliação de motoristas e profissionais de saúde;
- Histórico de atendimentos e medicações.

## Estrutura do repositório
- `docs/` → contém o relatório completo em PDF.
- `assets/` → imagens e diagramas do projeto.
- `sql/` → scripts de criação de tabelas (opcional).
- `README.md` → documentação resumida do projeto.

## Entidades principais
- Cliente (com dados pessoais, tipo de atendimento, grau de autismo);
- Representante Legal;
- Acompanhante;
- Motorista e Auxiliar;
- Veículo;
- Profissional de Saúde (Médico, Psicólogo, Enfermeiro, etc.);
- Hospital.

## Modelo Relacional (resumido)
O PDF contém todos os atributos e relacionamentos detalhados. Exemplo de entidade:

**Cliente**
- Nome
- CPF
- RG
- Endereço
- Data de Nascimento
- Número do SUS
- Renda Familiar
- Tipo de Atendimento (Público ou Particular)
- Grau de Autismo

## Documentação completa
📄 [Clique aqui para acessar o PDF](./docs/Projeto-Mini-Mundo.pdf)

## Licença
MIT © 2025 — Miguel Cavalcanti e Grupo 2
