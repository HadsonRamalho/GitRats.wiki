# Guia de Contribuição

<p align="center">
  <img src="https://github.com/user-attachments/assets/01f8a634-d9ec-49e6-82de-7ac386678f3a" />
</p>

Toda contribuição é bem-vinda. No entanto, para manter a consistência e a qualidade do código, algumas regras devem ser seguidas.

> [!IMPORTANT]
> Todas as contribuições devem seguir este guia.

## Padrão de Código

O código deste projeto segue um padrão definido para garantir legibilidade, consistência e manutenção simples.

Regras básicas:
- Utilize **nomes claros e consistentes** para variáveis, funções e classes.  
- **Evite duplicação de código** e mantenha funções pequenas e coesas.  
- Siga boas práticas de **organização e padronização** de componentes e módulos.  
- Toda alteração deve **passar nos testes existentes** e, se necessário, **incluir novos testes**.  

> [!TIP]  
> Nomeie funções e variáveis de forma descritiva. Isso facilita a revisão e manutenção.

> [!WARNING]  
> Evite duplicação de código ou funções muito longas, pois podem ser rejeitadas na revisão.

### Biome

O projeto utiliza o **[Biome](https://biomejs.dev/)** como linter e formatter para automatizar parte dessas regras.  
Antes de enviar qualquer contribuição, execute os comandos abaixo:

```bash
npm biome check .
npm biome format .
```

Caso queira verificar e corrigir diretamente utilize:

```bash
npm run lint
```

## Branches e Commits

As branches e mensagens de commit seguem o padrão **Conventional Commits**.  
Consulte a documentação oficial: [https://www.conventionalcommits.org/](https://www.conventionalcommits.org/)

### Padrão de Branch

Use nomes de branch no formato:

```text
tipo/descrição-breve
```

Exemplos:

```text
feat/adicionar-login
fix/erro-de-autenticacao
refactor/melhorar-performance
```

> [!WARNING]  
> Nunca altere diretamente a branch `main`.

### Padrão de Commit

Os commits devem seguir este formato:

```text
<tipo>(escopo opcional): descrição breve
```

Exemplos:

```text
feat(auth): adicionar endpoint de login
fix(ui): corrigir alinhamento do botão
chore: atualizar dependências
```

> [!TIP]  
> Use o corpo do commit para explicar *por que* a mudança foi feita, especialmente para alterações complexas.

Tipos comuns:  
- feat: nova funcionalidade  
- fix: correção de bug  
- refactor: melhoria de código sem mudança de comportamento  
- chore: tarefas de manutenção  
- docs: alterações na documentação  
- test: adição ou ajuste de testes  

## Guia do Projeto

1. Caso seja um colaborador externo, **faça um fork** do repositório.   
2. **Crie uma branch** a partir da `main` seguindo o padrão.  
3. **Implemente suas alterações** respeitando o padrão de código.  
4. **Execute o Biome** para checar e formatar o código.  
5. **Rode os testes** e garanta que todos passam.  
6. **Abra um Pull Request (PR)** descrevendo claramente o que foi alterado e o motivo.  
7. Aguarde a revisão e, se necessário, **faça os ajustes solicitados**.  

> [!TIP]  
> Mantenha seu PR pequeno e com commits claros. Isso facilita a revisão.

---

## Boas práticas finais

- Pequenos PRs são mais fáceis de revisar.  
- Sempre rode Biome e testes antes de commitar.  
- Documente decisões técnicas quando necessário.  
- Seja direto e claro nas descrições e discussões.