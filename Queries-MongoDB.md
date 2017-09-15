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

#### Recuperando submissões por prova por aluno informando o id da prova
```javascript
db.getCollection('submissoesProva').aggregate([
		{ $match: { prova: prova._id } },
		{ $group: {
			_id: '$user._id',
			submissoes: { $push: '$$CURRENT' },
			user: { $push: '$user' }
		} },
		{ $unwind: '$user' },
		{ $lookup: {
			from: 'users',
			localField: 'user',
			foreignField: '_id',
			as: 'user'
		}},
		{ $unwind: '$user' }
	]);
```

#### Identificando questões de uma determinada lista pelo enunciado começando com `[LX` onde X é o número da lista
```javascript
db.getCollection('questoes').find({
    enunciado: { $regex: /^\[L2/m }
})
```

#### Remover `\r\n` de todos os enunciados de questões de uma determinada lista
```javascript
db.getCollection('questoes').find({
    enunciado: { $regex: /^\[L2/m }
}).forEach(function(doc) {
    doc.enunciado = doc.enunciado.replace('\r\n', ' ')
    db.questoes.update({ _id: doc._id }, { $set: { enunciado: doc.enunciado }})
})
```

#### Submissões de uma certa questão com aluno e questão incluídos
```javascript
db.getCollection('submissoes').aggregate([
    {
        $lookup: {
            from: 'questoes',
            localField: 'questao', 
            foreignField: '_id',
            as: 'questao'
        }
    },
    { $unwind: '$questao' },
    {
        $match: {
            'questao.titulo': 'Um ponto em um retângulo'
        }
    },
    {
        $lookup: {
            from: 'users',
            localField: 'user',
            foreignField: '_id',
            as: 'user'
        }
    },
    { $unwind: '$user' }
])
```