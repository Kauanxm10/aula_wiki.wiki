# 1 **INTRODUÇÃO**

O objetivo desta especificação é definir com clareza e precisão as funcionalidades e restrições que terá o sistema a ser desenvolvido, o STACI (Sistema de Transporte Aéreo de Cargas Industriais), e é direcionado à equipe de desenvolvimento de software. Este documento será utilizado e verificado por todas as pessoas envolvidas na elaboração deste sistema, por isso está sujeito a modificações durante sua elaboração até a obtenção de sua aprovação. Assim que isso acontecer, o documento servirá de base para a equipe de desenvolvimento construir o sistema.
O sistema a ser construído tem como objetivo melhorar a forma como o sistema é operado atualmente e aumentar a quantidade de benefícios obtidos com ele. Desta forma, o sistema visa controlar todas as operações desenvolvidas pela transportadora de modo a controlar registros de aviões como datas e horários de voos, cargas suportadas, fabricantes, manutenções; dados sobre empregados e equipes de manutenções; e informações sobre pilotos e modelos de aviões autorizados e dentre outros serviços e regras de negócio necessários da GoAir.

##   1.1 REQUISITOS FUNCIONAIS

Na sequência, são apresentadas as funções do produto (requisitos funcionais), bem como a classificação de suas prioridades em relação aos subsistemas do STACI.

### 1.1.1 Lista de funções do subsistema Gerenciar informações de aviões

### Table

| Código | Requisito | Prioridade |
| ----------- | ----------- | ----------- | 
| RF1 | O sistema deve permitir o cadastro de aviões.|(X)Essencial ( )Desejável ( )opcional
| RF2 | O sistema deve permitir o cadastro de voos.|(X)Essencial ( )Desejável ( )opcional
| RF3 | O sistema deve permitir o cadastro de fabricante.|(X)Essencial ( )Desejável ( )opcional

Quadro 1 – Descrição das funções do subsistema Gerenciar informações de aviões

### 1.1.2 Lista de funções do subsistema Gerenciar informações de empregados

| Código | Requisito | Prioridade |
| ----------- | ----------- | ----------- | 
| RF09 | O sistema deve permitir o cadastro de empregados.|(X)Essencial ( )Desejável ( )opcional
| RF10 | O sistema deve permitir a listagem de empregados.|(X)Essencial ( )Desejável ( )opcional

Quadro 2 – Descrição das funções do subsistema Gerenciar informações de empregados

 ### 1.1.3 Lista de funções do subsistema Gerenciar informações de pilotos

| Código | Requisito | Prioridade |
| ----------- | ----------- | ----------- | 
| RF11 | O sistema deve permitir o cadastro de pilotos.|(X)Essencial ( )Desejável ( )opcional
| RF12 | O sistema deve permitir o cadastro de modelos.|(X)Essencial ( )Desejável ( )opcional
| RF13 | O sistema deve permitir a listagem de pilotos.|(X)Essencial ( )Desejável ( )opcional
| RF14 | O sistema deve permitir a listagem de modelos.|(X)Essencial ( )Desejável ( )opcional
| RF15 | O sistema deve permitir a exclusão de modelos.|(X)Essencial ( )Desejável ( )opcional

Quadro 3 – Descrição das funções do subsistema Gerenciar informações de pilotos

## 1.2 Requisitos não funcionais

Na sequência, são apresentados os requisitos não funcionais que representam declarações sobre a qualidade do comportamento do software ou, até mesmo, restrições sobre como ele produz um resultado desejado.

### Requisitos de software

| Requisito | Descrição|
| ----------- | ----------- | 
| SGBD | MySQL, versão 8.0 ou superior.|
| Linguagem de programação | Linguagem Java.|

Quadro 4 – Descrição dos requisitos não funcionais de software

### 1.2.2 Requisitos de segurança

| Requisito | Descrição|
| ----------- | ----------- | 
| Controle de acesso | O sistema deve ter o controle de acesso por usuário/subsistema|

Quadro 5 – Descrição dos requisitos não funcionais de segurança

## 1.3 REQUISITOS DE NEGÓCIO

Na sequência, são apresentadas os requisitos de negócio responsáveis por descrever as declarações que definem ou restringem aspectos de negócio e que deverão ser implementadas pelo sistema proposto.

| Código | Requisito | Descrição |
| ----------- | ----------- | ----------- | 
| RN01 | Manutenção única|A manutenção de um avião pode ser realizada somente por uma equipe de cada vez.|
| RN02 | Carga máxima|Os aviões de carga somente realizarão os voos quando possuírem a quantidade de carga para transporte igual a sua carga máxima.|
| RN03 | Manutenção preventiva|Todo avião deve receber uma checagem preventiva todo mês para conferência do seu estado geral.|

Quadro 6 – Descrição das regras de negócio

**Referências Bibliográficas**
BOOCH, G.; JACOBSON, I; RUMBAUGH, J. The unified modelling language user guide. 2. ed. Addison-Wesley, 2005.

IEEE. IEEE Recommended Practice for Software Requirements Specifications: IEEE Std 830-1998. New York: Institute of Electrical and Electronics Engineers, 1998. Disponível em: <https://ieeexplore.ieee.org/document/720574>. Acesso em: 02 set. 2021.

SOMMERVILLE, Ian. Engenharia de Software. São Paulo: Addison-Wesley, 2003.

