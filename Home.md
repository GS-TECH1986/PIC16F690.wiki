[PIC16F690](http://ww1.microchip.com/downloads/en/devicedoc/41262a.pdf)


[DIRECTIVAS](http://perso.wanadoo.es/pictob/directivas_mpasm.htm)

[INSTRUCTION SET](http://technology.niagarac.on.ca/staff/mboldin/18F_Instruction_Set/)
[16F INSTRUCTION](http://www.piclist.com/images/www/hobby_elec/e_pic3_1.htm)


[flowchart](https://www.draw.io/)[CLOUD](https://drive.google.com/drive/folders/0B0PuVXjSwea5LVpRLVgydXpLREE)
Welcome to the PIC16F690 wiki!
[simulator](https://drive.google.com/open?id=0B0PuVXjSwea5TjJJMl9FOGt0T00)

;Datasheet, instruction set, pin diagram, block diagram, file map, bank0, directivas, flowchart, easyeda, device list

;arduino, ccs c, pic simulator, proteus, mplab, programmer, P16F690 LIST, Retardos.inc, partsim, piccompileronline

; mpasm, picsimlab, tablas, cloud, PUNTOFLOTANTE, TODO PIC

 

;NOMBRE CARGADOR TOTALIFT

;FECHA: 01/12/17

;DEVICE: PIC16F690

 INCLUDE

List p=16f877a

RADIX hex

;-------------------------------------------------------------------------------------------------------------------------------

RLYA

RLYB

STOP

 SENSE

EQU

#DEFINE

;------------------------------------------------------------------------------------------------------------------------------------

__CONFIG _INTRC_OSC_NOCLKOUT 

__CONFIG   _CP_OFF & _DATA_CP_OFF & _LVP_OFF & _BOREN_OFF & _MCLRE_ON & _WDT_OFF & _PWRTE_ON & _INTOSC_OSC_NOCLKOUT

CBLOCK    ;DECLARACION DE VARIABLE Y CONSTANTES

W_TEMP

DIG1

DIG2

DIG3

DIG4

ENDC

ORG 0H

 goto inicio

ORG 4H
goto isr

inicio

 call DPY

 

call STOP

 

call CHRG 

call LEDTEST

 

DPY

bsf

call retardo

bcf

return

 STOP

call retardo

call dpy

return

DT

end

ENVIAR_LETRA

return

DESPLIEGUE

return

CONFIG_PUERTOS

 bsf STATUS,RP0 ; pongo rp0 a 1 y paso al banco1

movlw b'11111' ; cargo W con 11111

movwf trisa ; y paso el valor a trisa movlw b'00000000' ; cargo W con 00000000

movwf trisb ; y paso el valor a trisb

movlw b'11111'

movwf ADCON

bcf estado,5 ; pongo rp0 a 0 y regreso al banco0

return

MUESTREO

return

;
ISR

 org   0x04      ;Vector de interrupción
   
   movwf   w_temp      ;Copy W to TEMP register
   swapf   status,w   ;Swap status to be saved into W
   clrf   status      ;bank 0, regardless of current bank, Clears IRP,RP1,RP0
   movwf   status_temp   ;Save status to bank zero STATUS_TEMP register
   movf   pclath,w   ;Only required if using pages 1, 2 and/or 3
   movwf   pclath_temp   ;Save PCLATH into W
   clrf   pclath      ;Page zero, regardless of current page
   goto   isr      ;Salta a la rutina de interrupción

retfie

INICIO
GOTO
CALL DPY
SEND_STOP
SEND_CHRG
PRUEBA DPY


ADRESH
ADRESL
ADCON
ANSEL





EQU

CBLOCK

END

NOMBRE

btfsc
b'11111111'

movlw
movwf

PORTA
PORTB
PORTC

TRISA
TRISB
TRISC

ADCON
RETARDOS.INC
ADRESH
ADRESL

