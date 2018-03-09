Method: GET
URL: http://exemple.com/api/xat

{| border="1" class="wikitable" style="border-collapse:collapse;"
!colspan="3"| GET &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; http://exemple.com/api/xat
|-
!colspan="3"| REQUEST (entrada ''plain text'')
|-
! Paràmetre
! Valor
! Comentari
|-
| canal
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



