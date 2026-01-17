## 🎯 Objetivos da IA
- **Simular entrevistas** de vagas em tecnologia (programação, suporte, análise de dados, etc.).
- **Adaptar perguntas** para serem diretas, sem ambiguidades ou metáforas confusas.
- **Dar tempo de resposta** e permitir pausas, respeitando diferentes estilos de comunicação.
- **Oferecer feedback claro** e objetivo, sem julgamentos emocionais.

---

## 🧩 Estrutura das Perguntas
1. **Quebra-gelo (para reduzir ansiedade)**
   - "Você prefere trabalhar sozinho ou em equipe?"
   - "Qual linguagem de programação você gosta mais?"

2. **Técnicas (avaliar conhecimento)**
   - "Explique como funciona um loop `for`."
   - "Qual a diferença entre banco de dados relacional e não-relacional?"
   - "Você já trabalhou com versionamento de código? Qual ferramenta usou?"

3. **Situações práticas (simulação de problemas)**
   - "Imagine que um sistema parou de funcionar. Qual seria seu primeiro passo para investigar?"
   - "Se você recebesse uma tarefa sem instruções claras, o que faria?"

4. **Preferências e ambiente de trabalho**
   - "Você se sente mais confortável com comunicação escrita ou verbal?"
   - "Que tipo de suporte ou adaptação ajudaria você a trabalhar melhor?"

---

## 🔧 Exemplo em Python
```python
class EntrevistaTechAutista:
    def __init__(self):
        self.perguntas = [
            "Você prefere trabalhar sozinho ou em equipe?",
            "Qual linguagem de programação você gosta mais?",
            "Explique como funciona um loop for.",
            "Qual a diferença entre banco de dados relacional e não-relacional?",
            "Imagine que um sistema parou de funcionar. Qual seria seu primeiro passo para investigar?",
            "Você se sente mais confortável com comunicação escrita ou verbal?"
        ]
    
    def iniciar(self):
        for p in self.perguntas:
            print(p)
            resposta = input("Sua resposta: ")
            print(f"Obrigado por compartilhar: {resposta}\n")
```

---

## 🌱 Diferenciais para Autistas
- **Perguntas objetivas** → sem ironia ou metáforas.
- **Feedback estruturado** → exemplo: "Sua resposta mostra que você entende loops básicos."
- **Controle do ritmo** → permitir que o candidato avance no seu tempo.
- **Ambiente seguro** → sem julgamento, apenas prática.

---

## 🧩 Características do sistema
- **Perguntas claras e diretas** (sem metáforas ou ambiguidades).
- **Controle do ritmo** → você decide quando responder e quando avançar.
- **Feedback objetivo** → cada resposta recebe um comentário simples, sem julgamento.
- **Modo treino** → você pode repetir quantas vezes quiser.

---

## 🔧 Exemplo em Python (rodando no terminal)
```python
import time

class EntrevistaTechAutista:
    def __init__(self):
        self.perguntas = [
            ("Você prefere trabalhar sozinho ou em equipe?", "Não existe resposta certa, apenas sua preferência."),
            ("Qual linguagem de programação você gosta mais?", "Isso mostra suas afinidades técnicas."),
            ("Explique como funciona um loop for.", "Resposta avalia clareza na explicação."),
            ("Qual a diferença entre banco de dados relacional e não-relacional?", "Resposta avalia conhecimento em dados."),
            ("Imagine que um sistema parou de funcionar. Qual seria seu primeiro passo para investigar?", "Resposta avalia raciocínio lógico."),
            ("Você se sente mais confortável com comunicação escrita ou verbal?", "Isso ajuda a entender seu estilo de trabalho.")
        ]

    def iniciar(self):
        print("=== Simulação de Entrevista Tech ===\n")
        for pergunta, feedback in self.perguntas:
            print(pergunta)
            resposta = input("Sua resposta: ")
            time.sleep(1)  # pequena pausa para simular entrevista
            print(f"Feedback: {feedback}\n")
        print("Fim da entrevista! Você pode repetir para treinar mais.\n")

# Executar
if __name__ == "__main__":
    entrevista = EntrevistaTechAutista()
    entrevista.iniciar()
```

---

## 🎯 Como usar
1. Copie o código para um arquivo chamado `entrevista.py`.
2. Rode no terminal com:  
   ```bash
   python entrevista.py
   ```
3. Responda às perguntas no seu ritmo.
4. Leia o feedback simples para refletir sobre suas respostas.

---

## 🌱 Possíveis melhorias
- Adicionar **níveis de dificuldade** (básico, intermediário, avançado).
- Permitir **salvar respostas** em um arquivo para revisar depois.
- Criar **modo aleatório** para variar as perguntas.
- Incluir **perguntas comportamentais** (ex.: como você lida com prazos).

---
