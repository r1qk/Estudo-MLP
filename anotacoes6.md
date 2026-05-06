# Camada de saída

### dA2 = erro da rede
Fórmula: 
```
dA2 = (A2 - Y) / m
```

### dZ2 = erro da soma ponderada que passa pela sigmoide
Fórmula: 
```
dZ2 = dA2 * sigmoide_derivate(A2)
```

### dW2 = erro pra ajustar os pesos
Fórmula: 
```
dW2 = dZ2 @ A1.T
```

### dB2 = erro pra ajustar o bias
Fórmula: 
```
dB2 = np.sum(dZ2, axis=1, keepdims=True)
```

---
# Camada oculta 

### dA1 = erro da rede
Fórmula: 
```
dA1 = W2.T @ dZ2
```

### dZ1 = erro da soma ponderada que passa pela sigmoide
Fórmula: 
```
dZ1 = dA1 * sigmoide_derivate(A1)
```

### dW1 = erro pra ajustar os pesos
Fórmula: 
```
dW1 = dZ1 @ X.T
```

### dB2 = erro pra ajustar o bias
Fórmula: 
```
dB1 = np.sum(dZ1, axis=1, keepdims=True)
```



