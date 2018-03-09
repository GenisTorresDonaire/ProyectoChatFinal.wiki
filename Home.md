Method: GET
URL: http://exemple.com/api/xat

{| 
| GET http://exemple.com/api/xat
|-
| REQUEST (entrada ''plain text'')
|-
! Paràmetre
! Valor
! Comentari
|-
| id_grupo
| string
| canal de xat del què volem rebre els missatges
|-
!colspan="3"| RESPONSE (JSON)
|-
! Paràmetre
! Valor
! Comentari
|-
| status
| true/false
| ens informa si tot ha anat bé
|-
| missatges
| [ {"nick":"pere","missatge":"hola!"} , {...} , {...} ]
| llista de missatges del canal
|-
| missatge
| "canal inexistent"<br>"error intern"
| detalls del status de la comanda
|}



