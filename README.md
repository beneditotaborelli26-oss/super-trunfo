# super-trunfo
class Peca:
    def __init__(self, cor, x, y):
        self.cor = cor  # "branco" ou "preto"
        self.x = x
        self.y = y

    def movimentos_possiveis(self):
        return []

    def dentro_do_tabuleiro(self, x, y):
        return 0 <= x < 8 and 0 <= y < 8


class Peao(Peca):
    def movimentos_possiveis(self):
        movimentos = []
        direcao = -1 if self.cor == "branco" else 1
        # movimento simples
        if self.dentro_do_tabuleiro(self.x, self.y + direcao):
            movimentos.append((self.x, self.y + direcao))
        # movimento inicial (2 casas)
        if (self.cor == "branco" and self.y == 6) or (self.cor == "preto" and self.y == 1):
            if self.dentro_do_tabuleiro(self.x, self.y + 2 * direcao):
                movimentos.append((self.x, self.y + 2 * direcao))
        return movimentos


class Torre(Peca):
    def movimentos_possiveis(self):
        movimentos = []
        for i in range(8):
            if i != self.x:
                movimentos.append((i, self.y))  # horizontal
            if i != self.y:
                movimentos.append((self.x, i))  # vertical
        return movimentos


class Bispo(Peca):
    def movimentos_possiveis(self):
        movimentos = []
        for i in range(1, 8):
            movimentos += [
                (self.x + i, self.y + i),
                (self.x - i, self.y + i),
                (self.x + i, self.y - i),
                (self.x - i, self.y - i),
            ]
        return [(x, y) for x, y in movimentos if self.dentro_do_tabuleiro(x, y)]


class Cavalo(Peca):
    def movimentos_possiveis(self):
        movimentos = [
            (self.x + 2, self.y + 1), (self.x + 2, self.y - 1),
            (self.x - 2, self.y + 1), (self.x - 2, self.y - 1),
            (self.x + 1, self.y + 2), (self.x + 1, self.y - 2),
            (self.x - 1, self.y + 2), (self.x - 1, self.y - 2),
        ]
        return [(x, y) for x, y in movimentos if self.dentro_do_tabuleiro(x, y)]


class Rainha(Peca):
    def movimentos_possiveis(self):
        # Rainha = Torre + Bispo
        movimentos = Torre(self.cor, self.x, self.y).movimentos_possiveis()
        movimentos += Bispo(self.cor, self.x, self.y).movimentos_possiveis()
        return movimentos


class Rei(Peca):
    def movimentos_possiveis(self):
        movimentos = [
            (self.x + dx, self.y + dy)
            for dx in [-1, 0, 1]
            for dy in [-1, 0, 1]
            if not (dx == 0 and dy == 0)
        ]
        return [(x, y) for x, y in movimentos if self.dentro_do_tabuleiro(x, y)]


class Tabuleiro:
    def __init__(self):
        self.grade = [[None for _ in range(8)] for _ in range(8)]

    def adicionar_peca(self, peca):
        self.grade[peca.y][peca.x] = peca

    def mover_peca(self, peca, x, y):
        if (x, y) in peca.movimentos_possiveis():
            self.grade[peca.y][peca.x] = None
            peca.x, peca.y = x, y
            self.grade[y][x] = peca
            return True
        return False

    def mostrar(self):
        for y in range(8):
            linha = ""
            for x in range(8):
                if self.grade[y][x] is None:
                    linha += ". "
                else:
                    linha += self.grade[y][x].__class__.__name__[0] + " "
            print(linha)
        print()


# Exemplo de uso
if __name__ == "__main__":
    tab = Tabuleiro()

    torre = Torre("branco", 0, 0)
    cavalo = Cavalo("preto", 4, 4)
    rainha = Rainha("branco", 3, 3)

    tab.adicionar_peca(torre)
    tab.adicionar_peca(cavalo)
    tab.adicionar_peca(rainha)

    tab.mostrar()

    print("Movimentos possíveis da Rainha:", rainha.movimentos_possiveis())
    print("Movimentos possíveis do Cavalo:", cavalo.movimentos_possiveis())
