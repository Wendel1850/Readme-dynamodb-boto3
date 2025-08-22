import boto3

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('meu-tabela')

# Inserir um item
table.put_item(Item={'id': '1', 'nome': 'João'})

# Buscar um item
response = table.get_item(Key={'id': '1'})
item = response['Item']
print(item)

# Atualizar um item
table.update_item(Key={'id': '1'}, UpdateExpression='set nome = :nome', ExpressionAttributeValues={':nome': 'João Silva'})

# Remover um item
table.delete_item(Key={'id': '1'})
