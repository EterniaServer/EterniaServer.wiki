# Como configurar
> No fim da página se encontra a cópia padrão das configurações.
***
## schedule
```yml
schedule:
  hour: 20
  minute: 0
  second: 0
  delay: 12
```
* Define a que horário ele irá executar a primeira função (toda vez que iniciar o servidor) e define o intervalo (delay) entre cada uma das execuções.
***
## days
```yml
  days:
    sunday:
      '0': []
    saturday:
      '0': []
    tuesday:
      '0': []
    wednesday:
      '0': []
    thursday:
      '0': []
    friday:
      '0': []
    monday:
      '0': []
```
* Você irá definir em cada dia da semana uma entrada que é o tempo em segundos para uma lista de comandos serem executadas toda vez que o intervalo executar uma ação.
***
# Configuração padrão

```yml
# Caso precise de ajuda acesse https://github.com/EterniaServer/EterniaServer/wiki
schedule:
  hour: 20
  minute: 0
  second: 0
  delay: 12
  days:
    sunday:
      '0': []
    saturday:
      '0': []
    tuesday:
      '0': []
    wednesday:
      '0': []
    thursday:
      '0': []
    friday:
      '0': []
    monday:
      '0': []
```