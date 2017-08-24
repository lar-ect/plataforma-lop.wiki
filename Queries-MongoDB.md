Aqui serão documentadas queries interessantes do MongoDB para uso no sistema e referências futuras.

***

#### Recuperando a quantidade de submissões agrupada em intervalos de porcentagem de acerto
```javascript
db.getCollection('submissoes').aggregate([
    {
        $group: {
            _id: "$porcentagemAcerto",
            quantidade: { $sum: 1 }
        }
    }
])
```

#### Identificando questões de uma determinada lista pelo enunciado começando com `[LX` onde X é o número da lista
```javascript
db.getCollection('questoes').find({
    enunciado: { $regex: /^\[L2/m }
})
```