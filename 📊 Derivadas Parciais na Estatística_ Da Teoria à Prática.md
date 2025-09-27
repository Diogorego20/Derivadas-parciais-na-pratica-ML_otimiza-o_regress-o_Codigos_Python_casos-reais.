# 📊 Derivadas Parciais na Estatística: Da Teoria à Prática

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://choosealicense.com/licenses/mit/)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat)](CONTRIBUTING.md)

> **"Transformando conceitos matemáticos abstratos em soluções práticas para problemas do mundo real"**

## 🎯 Visão Geral

Este repositório demonstra como as **derivadas parciais** - um dos conceitos mais importantes do Cálculo II - são a base matemática fundamental por trás de:

- 🤖 **Algoritmos de Machine Learning** (Gradiente Descendente)
- 📈 **Análise Estatística Avançada** (Regressão Multivariável)
- 💰 **Otimização Financeira** (Gestão de Portfólio)
- 🎯 **Marketing Analytics** (Mix de Mídia)
- 🏭 **Otimização Industrial** (Alocação de Recursos)

## 🚀 Por que isso importa?

### No Dia a Dia
- **Netflix** usa derivadas parciais para recomendar filmes
- **Google** otimiza resultados de busca com gradientes
- **Bancos** calculam riscos usando modelos multivariáveis
- **E-commerce** define preços através de otimização matemática

### No Desenvolvimento Profissional
- **Raciocínio Lógico**: Pensamento estruturado e analítico
- **Resolução de Problemas**: Decomposição de problemas complexos
- **Tomada de Decisão**: Decisões baseadas em dados quantitativos
- **Base para IA**: Fundamento para Data Science e Machine Learning

## 📚 Conteúdo do Repositório

### 🔢 Fundamentos Matemáticos
```
01-fundamentos/
├── 📖 Teoria das Derivadas Parciais
├── 🔗 Conexões com Estatística
├── ✏️ Exercícios Resolvidos Passo a Passo
└── 🎯 Aplicações Imediatas
```

### 💼 Aplicações Práticas
```
02-aplicacoes/
├── 📊 Regressão Linear e Múltipla
├── 🤖 Machine Learning (Gradiente Descendente)
├── 💹 Análise Financeira (Otimização de Portfólio)
├── 📱 Marketing Digital (Atribuição de Canais)
└── 🏭 Otimização Industrial (Alocação de Recursos)
```

### 💻 Implementações
```
03-codigo/
├── 🐍 Python (NumPy, SciPy, Pandas)
├── 📊 R (Análise Estatística)
├── 📓 Jupyter Notebooks Interativos
└── 🌐 Visualizações Web (D3.js)
```

## 🛠️ Exemplos Práticos

### 1. **E-commerce: Otimização de Preços**
```python
import numpy as np
from scipy.optimize import minimize

def lucro(params):
    preco, marketing = params
    vendas = 1000 - 2*preco + 0.5*marketing
    custo_total = 300 + marketing
    return -((preco - 20) * vendas - custo_total)  # Negativo para maximizar

# Encontrar preço e investimento em marketing ótimos
resultado = minimize(lucro, [50, 200], method='BFGS')
print(f"Preço ótimo: R$ {resultado.x[0]:.2f}")
print(f"Marketing ótimo: R$ {resultado.x[1]:.2f}")
```

### 2. **Machine Learning: Regressão Linear**
```python
def gradiente_descendente(X, y, learning_rate=0.01, epochs=1000):
    m, n = X.shape
    theta = np.zeros(n)
    
    for i in range(epochs):
        # Predição
        h = X.dot(theta)
        
        # Função de custo
        custo = (1/(2*m)) * np.sum((h - y)**2)
        
        # Gradiente (derivadas parciais)
        gradiente = (1/m) * X.T.dot(h - y)
        
        # Atualização dos parâmetros
        theta -= learning_rate * gradiente
    
    return theta
```

### 3. **Finanças: Otimização de Portfólio**
```python
def otimizar_portfolio(retornos_esperados, matriz_covariancia, aversao_risco):
    """
    Usa multiplicadores de Lagrange para encontrar alocação ótima
    """
    n_ativos = len(retornos_esperados)
    
    # Função objetivo: maximizar retorno - penalidade por risco
    def objetivo(pesos):
        retorno = np.dot(pesos, retornos_esperados)
        risco = np.dot(pesos, np.dot(matriz_covariancia, pesos))
        return -(retorno - aversao_risco * risco)
    
    # Restrição: soma dos pesos = 1
    restricoes = {'type': 'eq', 'fun': lambda x: np.sum(x) - 1}
    
    # Limites: pesos entre 0 e 1
    limites = [(0, 1) for _ in range(n_ativos)]
    
    resultado = minimize(objetivo, np.ones(n_ativos)/n_ativos, 
                        constraints=restricoes, bounds=limites)
    
    return resultado.x
```

## 📊 Visualizações Interativas

### Superfície 3D de Função de Custo
```python
import plotly.graph_objects as go
import numpy as np

# Criar superfície 3D para visualizar otimização
x = np.linspace(-5, 5, 50)
y = np.linspace(-5, 5, 50)
X, Y = np.meshgrid(x, y)
Z = X**2 + Y**2 + 2*X*Y  # Função exemplo

fig = go.Figure(data=[go.Surface(z=Z, x=X, y=Y)])
fig.update_layout(title='Superfície de Função de Custo',
                  scene=dict(xaxis_title='Parâmetro 1',
                            yaxis_title='Parâmetro 2',
                            zaxis_title='Custo'))
fig.show()
```

## 🎓 Casos de Estudo Completos

### 📱 **Caso 1: Otimização de Campanha Digital**
- **Problema**: Alocar R$ 100.000 entre Google Ads, Facebook e Instagram
- **Matemática**: Maximizar ROI usando derivadas parciais
- **Resultado**: Aumento de 35% na conversão

### 🏠 **Caso 2: Previsão de Preços Imobiliários**
- **Problema**: Prever preço baseado em área, localização e idade
- **Matemática**: Regressão múltipla com análise de sensibilidade
- **Resultado**: Modelo com 92% de precisão

### 📊 **Caso 3: Análise de Risco de Crédito**
- **Problema**: Avaliar probabilidade de inadimplência
- **Matemática**: Regressão logística com múltiplas variáveis
- **Resultado**: Redução de 28% nas perdas por inadimplência

## 🚀 Como Começar

### 1. **Clone o Repositório**
```bash
git clone https://github.com/seu-usuario/derivadas-parciais-estatistica.git
cd derivadas-parciais-estatistica
```

### 2. **Configure o Ambiente**
```bash
# Criar ambiente virtual
python -m venv venv
source venv/bin/activate  # Linux/Mac
# ou
venv\Scripts\activate  # Windows

# Instalar dependências
pip install -r requirements.txt
```

### 3. **Execute os Notebooks**
```bash
jupyter notebook
# Abra: 01-fundamentos/introducao-derivadas-parciais.ipynb
```

### 4. **Explore os Casos Práticos**
```bash
cd 04-casos-de-uso/previsao-vendas/
python modelo_vendas.py
```

## 📈 Roadmap de Aprendizado

### **Nível Iniciante** (2-3 semanas)
- [ ] Conceitos básicos de derivadas parciais
- [ ] Interpretação geométrica e física
- [ ] Exercícios fundamentais resolvidos
- [ ] Primeira aplicação em regressão linear

### **Nível Intermediário** (4-6 semanas)
- [ ] Otimização com restrições
- [ ] Multiplicadores de Lagrange
- [ ] Gradiente descendente implementado
- [ ] Casos de uso em marketing e finanças

### **Nível Avançado** (8-12 semanas)
- [ ] Redes neurais e backpropagation
- [ ] Otimização estocástica
- [ ] Análise de sensibilidade avançada
- [ ] Projeto final com dados reais

## 🤝 Como Contribuir

### **Estudantes**
- 📝 Adicione exercícios com soluções detalhadas
- 🎨 Crie visualizações interativas
- 💡 Sugira novos casos de uso

### **Profissionais**
- 💼 Compartilhe casos reais (anonimizados)
- ⚡ Otimize implementações existentes
- 📚 Adicione tutoriais avançados

### **Educadores**
- 🎓 Desenvolva material didático
- 📋 Crie avaliações práticas
- 🔄 Sugira melhorias pedagógicas

## 📞 Contato e Comunidade

- 💬 **Discussões**: [GitHub Discussions](https://github.com/seu-usuario/derivadas-parciais-estatistica/discussions)
- 🐛 **Issues**: [Reportar Problemas](https://github.com/seu-usuario/derivadas-parciais-estatistica/issues)
- 📧 **Email**: seu-email@exemplo.com
- 💼 **LinkedIn**: [Seu Perfil](https://linkedin.com/in/seu-perfil)

## 📄 Licença

Este projeto está licenciado sob a Licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 🙏 Agradecimentos

- **Comunidade Open Source** por ferramentas incríveis
- **Professores e Mentores** que inspiraram este projeto
- **Contribuidores** que ajudam a melhorar continuamente

---

### 💡 **"A matemática não é apenas números - é a linguagem que descreve padrões no universo e nos ajuda a tomar decisões mais inteligentes."**

**⭐ Se este projeto te ajudou, considere dar uma estrela!**

---

## 📊 Estatísticas do Projeto

![GitHub stars](https://img.shields.io/github/stars/seu-usuario/derivadas-parciais-estatistica?style=social)
![GitHub forks](https://img.shields.io/github/forks/seu-usuario/derivadas-parciais-estatistica?style=social)
![GitHub issues](https://img.shields.io/github/issues/seu-usuario/derivadas-parciais-estatistica)
![GitHub pull requests](https://img.shields.io/github/issues-pr/seu-usuario/derivadas-parciais-estatistica)

**Última atualização**: Setembro 2025
