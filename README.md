# 🚛 Simulador de Coleta de Lixo — Teresina

Simulação em **Java** da coleta de lixo urbano de Teresina (PI): caminhões pequenos recolhem o lixo das zonas da cidade, descarregam em estações de transferência e caminhões grandes levam a carga até o aterro. No fim, o sistema gera um relatório com o total gerado, coletado e as viagens feitas.

Projeto acadêmico do iCEV com foco em **estruturas de dados**, implementadas do zero, sem usar `java.util` para listas e filas.

## ✨ Funcionalidades

- **5 zonas** (Sul, Norte, Leste, Sudeste e Centro), cada uma gerando uma quantidade aleatória de lixo por dia
- **Caminhões pequenos** de 2, 4, 8 e 10 toneladas, com limite de viagens por dia
- **Caminhões grandes** de 20 toneladas com tempo de tolerância de espera nas estações
- **2 estações de transferência** (Norte e Sul) com fila de caminhões esperando para descarregar
- Simulação em **tempo real** com `Timer`, podendo **pausar e continuar**
- **Salvar e carregar** o estado da simulação (serialização em arquivo)
- **Relatório final** por zona e por caminhão

## 🧱 Estrutura

```
SimuladorDeLixo/src
├── EstruturasDeDados/   # No, Lista e Fila genéricas feitas à mão
├── Modelo/              # Zona, caminhões (abstratos + padrão) e estações
├── Mecanismo/           # Simulador: tempo, eventos, relatório e persistência
└── Utilitarios/App.java # Ponto de entrada
```

Também estão no repositório o relatório completo (`.docx`), os slides da apresentação e a documentação Javadoc em `SimuladorDeLixo/doc`.

## 🛠️ Tecnologias

Java · Programação Orientada a Objetos (herança, classes abstratas) · Listas e filas encadeadas · Serialização

## ▶️ Como executar

```bash
cd SimuladorDeLixo/src
javac -d ../bin $(find . -name "*.java")
java -cp ../bin Utilitarios.App
```

O `App` inicia uma simulação de 5 minutos e imprime o andamento e o relatório no terminal.

---
Feito por [Luis Guilherme](https://github.com/lguimorais)
