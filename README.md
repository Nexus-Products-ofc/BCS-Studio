# BCS Studio

**Bend Control System** — Calculadora de Dobra de Chapas

Repositório oficial para acomodar o aplicativo **BCS Studio** e todas as suas versões.

## Sobre o projeto

O BCS Studio é uma ferramenta desktop (Python + CustomTkinter) desenvolvida para auxiliar no cálculo de profundidade de dobra (bend value) em prensas dobradeiras.

### Funcionalidades principais
- Cálculo geométrico de penetração com base na abertura do canal (V), espessura da chapa, ângulo e altura do prisma
- Compensação de memória por espessura de chapa (aprendizado prático)
- Configurações salvas por tipo de chapa (canal e altura do prisma)
- Interface moderna e intuitiva

### Versões disponíveis
Este repositório foi criado para receber as versões do aplicativo (V1.5, V1.8, V1.9, V2.0, V2.5 e futuras).

## Como usar

1. Clone o repositório
2. Instale as dependências:
   ```bash
   pip install customtkinter
   ```
3. Execute a versão desejada:
   ```bash
   python "calculadora_dobra_usk V2.5.py"
   ```

## Estrutura prevista

```
BCS-Studio/
├── README.md
├── versions/          # (futuro) versões do aplicativo
└── memory/            # arquivos de memória e configuração (gerados em runtime)
```

---

Desenvolvido para uso industrial em dobramento de chapas metálicas.
