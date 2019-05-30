## Módulo `device`
O módulo `device` é responsável pelos dispositivos não provisionados. Este módulo possui o comando _list_, detalhado a seguir:

### Comando `list`
_**[CORE REQUIRED]**_
Este comando lista o _UUID_ dos dispositivos ativos e ainda não provisionados. Este comando é útil para descobrir o _UUID_ do dispositivo atual na etapa de provisionamento. Esse comando não possui fim e não retorna erro. Deste modo, para encerra-lo é necessário pressionar `Ctrl+C` no terminal que o comando estiver ativo. O formato do comando é demonstrado abaixo:
```
(UNIX)
python3 bluebees.py device list
(Windows)
python bluebees.py device list
```