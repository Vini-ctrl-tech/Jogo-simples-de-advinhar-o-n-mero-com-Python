# Jogo-simples-de-advinhar-o-n-mero-com-Python
Este repositório é um jogo simples de console desenvolvido em Python onde o jogador deve adivinhar um número aleatório gerado pelo computador entre 1 e 100. Funcionando da seguinte maneira o computador escolhe um número secreto entre 1 e 100 de forma aleatória, com intuito de acertar. Desenvolvido como projeto de estudo da linguagem Python!.
Jogo simples de advinhar o número aleatório
adivinhe_o_numero.py
import random


def jogar():
    # Computador escolhe um número aleatório de 1 a 100
    numero_secreto= random.randint(1,100)
tentativas= 0

print("Bem-vindo ao jogo Advinhe o Número!")
print("Estou pensando um número entre 1 e 100. Tente advinhar qual é!")

# Loop para o usuário continuar tentando
while True:
    try:
         # Pede o palpite do usuário
         palpite = int(input("\nDigite seu palpite: "))
         tentativas+= 1
         
         #Verifica as condições
         if palpite == numero_secreto:
             print( f"Parabéns! Você acertou o número ( numero secreto:)")
             print(f"Você acertou em {tentativas} tentativas.")
                break
            elif palpite > numero_secreto:
                print("Muito alto! Tente um número menor.")
            else:
                print("Muito baixo! Tente um número maior.")
        
        except ValueError:
            print("Por favor, digite apenas números válidos.")
            # Inicia o jogo
if __name__ == "__main__":
    jogar()
    git push -u origin main
