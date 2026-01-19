# Types disponíveis

A bevi-icon exporta diversos types TypeScript que você pode utilizar em seu projeto. Esta página documenta todos os types disponíveis e suas aplicações práticas.

## BvIconName

Type que contém todos os nomes de ícones cadastrados na biblioteca. Ideal para criar autocomplete robusto e garantir type-safety ao referenciar ícones.

### Importação
```typescript
import type { BvIconName } from "icon-lib";
```

### Quando usar
- Ao criar componentes que recebem nomes de ícones como props
- Para validação de tipos em funções que manipulam ícones
- Em selecionadores ou buscadores de ícones customizados

### Exemplo de uso
```typescript
interface ButtonProps {
  icon: BvIconName;
  label: string;
}

function IconButton({ icon, label }: ButtonProps) {
  return <button><Icon name={icon} /> {label}</button>;
}
```

---

## BvIconType

Type completo que representa a estrutura de um ícone individual. É o type mais robusto do projeto, contendo todas as propriedades de um ícone incluindo metadados, variantes e tags.

### Importação
```typescript
import type { BvIconType } from "icon-lib";
```

### Estrutura
```typescript
type BvIconType = {
  id: string;
  name: string;
  displayName: BvIconName;
  status: "active" | "inactive";
  tags: readonly string[];
  variants: BvIconVariants;
  metadata: BvMetadata;
};
```

### Quando usar
- Ao trabalhar com objetos de ícones individuais retornados de `allBvIcons`
- Para tipar funções que processam ou filtram ícones
- Em componentes que exibem informações detalhadas sobre um ícone

### Exemplo de uso
```typescript
function getActiveIcons(icons: BvIconType[]): BvIconType[] {
  return icons.filter(icon => icon.status === "active");
}
```

---

## BvIconRegistry

Type que representa o registro completo de todos os ícones da biblioteca. Essencial quando você precisa trabalhar com a coleção completa de ícones e seus metadados.

### Importação
```typescript
import type { BvIconRegistry } from "icon-lib";
```

### Quando usar
- Ao criar ferramentas que precisam acessar todos os ícones disponíveis
- Para implementar sistemas de busca ou filtros
- Em dashboards ou páginas de documentação que listam todos os ícones

### Exemplo de uso
```typescript
import { allBvIcons } from "icon-lib";
import type { BvIconRegistry } from "icon-lib";

function searchIcons(query: string): BvIconRegistry {
  return allBvIcons.filter(icon => 
    icon.name.toLowerCase().includes(query.toLowerCase())
  );
}
```

---

## BvIconVariants

Type que define as variantes visuais disponíveis para cada ícone. Como explicado na [documentação de uso](https://github.com/BeviProjects/bevi-icon/wiki/03-Propriedades#variante), todos os ícones possuem múltiplas variantes e pesos.

### Importação
```typescript
import type { BvIconVariants } from "icon-lib";
```

### Estrutura
```typescript
type BvIconVariants = {
  variant: readonly ("solid" | "duo" | "dark" | "light")[];
  weight: readonly (400 | 600)[];
};
```

### Quando usar
- Ao criar componentes que permitem seleção de variantes
- Para validar combinações de variante e peso disponíveis
- Em interfaces de customização de ícones

### Exemplo de uso
```typescript
function IconPreview({ iconName, variants }: { 
  iconName: BvIconName; 
  variants: BvIconVariants;
}) {
  return (
    <div>
      {variants.variant.map(v => (
        <Icon key={v} name={iconName} variant={v} />
      ))}
    </div>
  );
}
```

---

## BvMetadata

Type que contém os metadados de versionamento e histórico de cada ícone. Útil para rastrear quando ícones foram adicionados ou atualizados.

### Importação
```typescript
import type { BvMetadata } from "icon-lib";
```

### Estrutura
```typescript
type BvMetadata = {
  createdAt: string;
  updatedAt: string;
  addedIn: string;
  updatedIn: string;
  iconVersion: string;
};
```

### Quando usar
- Para exibir informações de changelog ou histórico
- Ao filtrar ícones por data de adição ou atualização
- Em ferramentas de auditoria ou documentação automatizada

### Exemplo de uso
```typescript
function getRecentlyAddedIcons(icons: BvIconType[]): BvIconType[] {
  const oneMonthAgo = new Date();
  oneMonthAgo.setMonth(oneMonthAgo.getMonth() - 1);
  
  return icons.filter(icon => 
    new Date(icon.metadata.createdAt) > oneMonthAgo
  );
}
```

---

## Dicas de uso

### Combinando types
Você pode combinar múltiplos types para criar estruturas mais complexas:

```typescript
import type { BvIconName, BvMetadata } from "icon-lib";

interface IconWithMetadata {
  name: BvIconName;
  metadata: BvMetadata;
}
```

### Type-safety garantido
Todos os types são gerados automaticamente a partir dos ícones registrados, garantindo que seu código sempre esteja sincronizado com os ícones disponíveis na biblioteca.

### Autocomplete inteligente
Ao usar esses types em sua IDE, você terá autocomplete completo para nomes de ícones, variantes e todas as propriedades disponíveis.