

# Algoritmo en PSeInt Cajero

```plaintext
Proceso CajeroAutomatico

	Definir saldo, retiro Como Entero;
	saldo <- 500;
	Escribir "¿Cuánto desea retirar?";
	Leer retiro;
	Si retiro <= saldo Entonces
		Escribir "Retire su dinero";
		saldo <- saldo - retiro;
	Sino
		Escribir "Fondos insuficientes";
	FinSi
FinProceso 
```

# Codigo de Diagrama

```plaintext
config:
  theme: redux
  layout: fixed
---
flowchart TD
    n8[" "] --> n9[" "]
    n10[" "] --> D["saldo = 500"]
    n11[" "] --> n1["escribir ¿ Cuanto desea retirar ?"]
    n12[" "] --> n2["leer retiro"]
    n13[" "] --> n14[" "]
    n15[" "] --> n16[" "]
    n17[" "] --> n18[" "]
    n19[" "] --> n20[" "]
    n21[" "] --- n22[" "]
    n23[" "] --- n24[" "]
    n25[" "] --- n26[" "]
    n27[" "] --> n28[" "]
    A(["Cajero Automatico"])
    C["Definir saldo, retiro como entero"]
    n3["retiro =&lt; saldo"]
    n4["escribir fondos insuficientes"]
    n5["escribir retire su dinero"]
    n6["saldo = saldo - retiro"]
    n29(["Fin"])
    n30["no"]
    n31["si"]
    n8@{ shape: anchor}
    n9@{ shape: anchor}
    n10@{ shape: anchor}
    n11@{ shape: anchor}
    n1@{ shape: lean-r}
    n12@{ shape: anchor}
    n2@{ shape: lean-l}
    n13@{ shape: anchor}
    n14@{ shape: anchor}
    n15@{ shape: anchor}
    n16@{ shape: anchor}
    n17@{ shape: anchor}
    n18@{ shape: anchor}
    n19@{ shape: anchor}
    n20@{ shape: anchor}
    n21@{ shape: anchor}
    n22@{ shape: anchor}
    n23@{ shape: anchor}
    n24@{ shape: anchor}
    n25@{ shape: anchor}
    n26@{ shape: anchor}
    n27@{ shape: anchor}
    n28@{ shape: anchor}
    n3@{ shape: diam}
    n4@{ shape: lean-r}
    n5@{ shape: lean-r}
    n6@{ shape: rect}
    n30@{ shape: text}
    n31@{ shape: text}
```
# Diagrama 

![...]( ![alt text](image.png) )