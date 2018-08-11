# Testes

Hoje, estou escrevendo os testes do `LocalDataManager`.

Uma dúvida que tive foi:
  - Quando eu testo meu `LocalDataManager`, um dos testes será algo como
testar um `insert`, então, como eu irei verificar se meu item
foi adicionado ao banco?

Minha primeira solução foi usar outro método do `LocalDataManager` no teste,
porém, pensei "se eu estou testando meu `LocalDataManager`, eu não _confio_
nessa `Classe` ainda, logo não é uma boa ideia usar um teste de uma classe
que não tenho certeza que funciona para validar algo dentro do meu teste".
Outro pronto, comentado pelo @ronanrodrigo

> **contra**:
>
> se o get parar de funcionar, o teste de create vai falhar. e o teste de create deveria falhar somente se o create for _“estragado”_

Então, pensei em fazer da seguinte maneira:

- Adicionar um
[*observer*](https://developer.apple.com/documentation/coredata/nsmanagedobjectcontext)
no meu `NSManagedObjectContext` que foi injetado no `LocalDataManager`
durante os testes. Dessa forma, eu irei saber quando o meu _item_ foi
adicionado ao banco. :smile:
