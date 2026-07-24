# Sistema simples de Controle de Estoque. 

# Lista de produtos cadastrados no sistema
lista_produtos = [
    {'id': 1, 'nome': 'Resma de papel A4', 'estoque': 100},
    {'id': 2, 'nome': 'Caneta Azul', 'estoque': 50},
    {'id': 3, 'nome': 'Caixa arquivo', 'estoque': 30},
    {'id': 4, 'nome': 'Toner de impressora', 'estoque': 15}
]

# Lista que irá armazenar as movimentações de entrada e saída
lista_movimentacoes = []


# Função para mostrar todos os produtos cadastrados
def mostrar_produtos():
    print('---------------------------------------------')
    print('-------------PRODUTOS CADASTRADOS-----------')

    for produto in lista_produtos:
        print(f"ID: {produto['id']} | Produto: {produto['nome']} | Estoque: {produto['estoque']}")


# Função para buscar um produto pelo ID informado
def buscar_produto(id_produto):
    for produto in lista_produtos:
        if produto['id'] == id_produto:
            return produto

    return None


# Função para registrar a entrada de produtos no estoque
def registrar_entrada():
    print('---------------------------------------------')
    print('-----------MENU ENTRADA DE PRODUTO-----------')

    mostrar_produtos()

    try:
        id_produto = int(input("Informe o ID do produto: "))
        produto = buscar_produto(id_produto)

        if produto is None:
            print("Produto não encontrado.")
            return

        quantidade = int(input("Informe a quantidade recebida: "))

        if quantidade <= 0:
            print("A quantidade deve ser maior que zero.")
            return

        data = input("Informe a data da entrada: ")

        if data == "":
            print("A data da entrada é obrigatória.")
            return

        # Atualiza automaticamente o estoque após a entrada
        produto['estoque'] += quantidade

        # Registra a movimnetação realizada
        movimentacao = {
            'tipo': 'Entrada',
            'produto': produto['nome'],
            'quantidade': quantidade,
            'data': data,
            'responsavel': 'Almoxarifado'
        }

        lista_movimentacoes.append(movimentacao.copy())

        print("Entrada registrada com sucesso!")
        print(f"Estoque atual de {produto['nome']}: {produto['estoque']}")

    except:
        print("Valor inválido. Tente novamente.")


# Função para registrar a saída de produtos do estoque
def registrar_saida():
    print('---------------------------------------------')
    print('------------MENU SAÍDA DE PRODUTO------------')

    mostrar_produtos()

    try:
        id_produto = int(input("Informe o ID do produto: "))
        produto = buscar_produto(id_produto)

        if produto is None:
            print("Produto não encontrado.")
            return

        quantidade = int(input("Informe a quantidade retirada: "))

        if quantidade <= 0:
            print("A quantidade deve ser maior que zero.")
            return

        # Validação para não permitir saída maior que o estoque atual
        if quantidade > produto['estoque']:
            print("Saída não permitida. Quantidade insuficiente em estoque.")
            return

        data = input("Informe a data da saída: ")
        responsavel = input("Informe o responsável pela retirada: ")

        if data == "" or responsavel == "":
            print("Data e responsável são obrigatórios.")
            return

        # Atualiza automaticamente o estoque após a saída
        produto['estoque'] -= quantidade

        # Registra a movimentação realizada
        movimentacao = {
            'tipo': 'Saida',
            'produto': produto['nome'],
            'quantidade': quantidade,
            'data': data,
            'responsavel': responsavel
        }

        lista_movimentacoes.append(movimentacao.copy())

        print("Saída registrada com sucesso!")
        print(f"Estoque atual de {produto['nome']}: {produto['estoque']}")

    except:
        print("Valor inválido. Tente novamente.")


# FUnção para consultar a situação atual do estoque
def consultar_estoque():
    print('---------------------------------------------')
    print('-------------MENU CONSULTAR ESTOQUE----------')

    mostrar_produtos()


# -------- Main --------
print('Bem-vindo ao Sistema de Controle de Estoque de Daniel Victor Sousa Mota.')

# Loop referente ao menu principal:
while True:
    print('---------------------------------------------')
    print('---------------MENU PRINCIPAL----------------')
    print('Escolha a opção desejada: ')
    print('1 - Registrar entrada de produto')
    print('2 - Registrar saída de produto')
    print('3 - Consultar estoque')
    print('4 - Sair')
    opc = input(">>")

    # Conforme a opção selecionada sera chamada a função correspondente
    if opc == '1':
        registrar_entrada()
    elif opc == '2':
        registrar_saida()
    elif opc == '3':
        consultar_estoque()
    elif opc == '4':
        print("Programa encerrado.")
        break
    else:
        print("Opção inválida.")
