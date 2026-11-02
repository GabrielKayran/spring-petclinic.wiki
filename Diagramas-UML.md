# Diagramas UML

Os 11 diagramas ficam em [`docs/uml`](https://github.com/GabrielKayran/spring-petclinic/blob/main/docs/uml/README.md), com a fonte PlantUML (`puml/`) e as imagens exportadas (`svg/`, `png/`). O painel também os mostra na seção **U**, porque o Dockerfile copia `docs/uml/svg` para dentro da imagem.

| Nº | Diagrama | Ligação com o código | Página da wiki |
|---|---|---|---|
| 01 | [Casos de uso](https://github.com/GabrielKayran/spring-petclinic/blob/main/docs/uml/svg/01_casos_de_uso.svg) | controllers de `owner`, `vet`, `report` | [Arquitetura](Arquitetura-e-pacotes) |
| 02 | [Classes do domínio](https://github.com/GabrielKayran/spring-petclinic/blob/main/docs/uml/svg/02_classes_dominio.svg) | `model`, `owner`, `vet` | [Domínio e banco](Modelo-de-dominio-e-banco) |
| 03 | [Componentes da arquitetura](https://github.com/GabrielKayran/spring-petclinic/blob/main/docs/uml/svg/03_componentes_arquitetura.svg) | todos os pacotes | [Arquitetura](Arquitetura-e-pacotes) |
| 04 | [Sequência: registro de visita](https://github.com/GabrielKayran/spring-petclinic/blob/main/docs/uml/svg/04_sequencia_registro_visita.svg) | `VisitController` → evento → `VisitReminderListener` | [Observer](Observer-e-Async) |
| 05 | [Classes: Strategy](https://github.com/GabrielKayran/spring-petclinic/blob/main/docs/uml/svg/05_classes_strategy.svg) | pacote `pricing` | [Strategy](Strategy-preco-da-consulta) |
| 06 | [Classes: Observer](https://github.com/GabrielKayran/spring-petclinic/blob/main/docs/uml/svg/06_classes_observer.svg) | pacote `reminder` | [Observer](Observer-e-Async) |
| 07 | [Classes: Spring AOP](https://github.com/GabrielKayran/spring-petclinic/blob/main/docs/uml/svg/07_classes_aop.svg) | pacote `audit` | [AOP](AOP-auditoria) |
| 08 | [Sequência: gRPC](https://github.com/GabrielKayran/spring-petclinic/blob/main/docs/uml/svg/08_sequencia_grpc.svg) | `GrpcDemoClient` → `VetGrpcService` → `VetRepository` | [RMI e gRPC](RMI-e-gRPC) |
| 09 | [Implantação local](https://github.com/GabrielKayran/spring-petclinic/blob/main/docs/uml/svg/09_implantacao_execucao_local.svg) | `application.properties`, H2, portas 8080/9090 | [Como executar](Como-executar) |
| 10 | [Atividade: cadastro de pet](https://github.com/GabrielKayran/spring-petclinic/blob/main/docs/uml/svg/10_atividade_cadastro_pet.svg) | `PetController.processCreationForm` | [Concorrência](Concorrencia-e-virtual-threads#condição-de-corrida-pet-com-nome-duplicado) |
| 11 | [Implantação: Render + Neon](https://github.com/GabrielKayran/spring-petclinic/blob/main/docs/uml/svg/11_implantacao_producao_render_neon.svg) | `Dockerfile`, `render.yaml` | [Como executar](Como-executar#produção-render--neon) |

## Exemplo: sequência do registro de visita

![Sequência do registro de visita](https://raw.githubusercontent.com/GabrielKayran/spring-petclinic/main/docs/uml/svg/04_sequencia_registro_visita.svg)

Lendo junto com o código:

1. O navegador envia `POST /owners/1/pets/1/visits/new`.
2. O proxy do `VisitController` passa pelo `AuditAspect` ([AOP](AOP-auditoria)).
3. `owners.save(owner)` grava a visita (linha 116).
4. `events.publishEvent(...)` publica o `VisitRegisteredEvent` (linha 118).
5. O Spring entrega o evento ao `VisitReminderListener` num executor `@Async` e a requisição já responde com o redirect.
6. Dois segundos depois, em outra thread, o lembrete é "enviado".

## Editando um diagrama

Alterar o `.puml` não atualiza as imagens. Depois de editar, exporte de novo o `.svg` (e o `.png`), por exemplo com a extensão PlantUML do VS Code ou com `java -jar plantuml.jar -tsvg docs/uml/puml/04_sequencia_registro_visita.puml`.
