# Formation : L'initialisation des variables d'Enums

## Objectifs
- Comprendre ce qu'est un Enum en PHP et ses avantages
- Apprendre à déclarer des Enums
- Comprendre comment instancier et utiliser des Enums au sein d'une classe
- Explorer des exemples pratiques et des cas d'utilisation

---

## 1. Introduction aux Enums en PHP

- **Qu'est-ce qu'un Enum ?**  
  Un Enum (énumération) est un type spécial qui représente un ensemble fixe de valeurs possibles.
- **Avantages des Enums :**  
  - Sécurité de type améliorée  
  - Maintenance et lisibilité du code facilitées  
  - Réduction des risques d'erreurs grâce à la limitation des valeurs autorisées
- **Exigence de version PHP :**  
  Les Enums sont disponibles à partir de PHP 8.1.

---

## 2. Déclaration des Enums en PHP

### 2.1 Pure Enum
```php
enum Statut {
    case EnAttente;
    case Approuve;
    case Rejete;
}
```
### 2.2 Backed Enum

```php
enum Statut: string {
    case EnAttente = 'en_attente';
    case Approuve = 'approuve';
    case Rejete = 'rejete';
}
```

Associe chaque cas à une valeur scalaire (string ou int).


## 3. Instanciation des Enums dans une classe
### 3.1 Utiliser un Enum comme propriété de classe

```php
### Option 1 for non nullable enums
class Commande {
    #[ORM\Column(name: 'statut', type: 'string', length: 25, nullable: false, enumType: Statut::class, options: ['default' => 'en_attente'])]
    private Statut $statut = Statut::EnAttente;

### Option 2
class Commande {
    private Statut $statut;

    public function __construct(Statut $statut = Statut::EnAttente) {
        $this->statut = $statut;
    }

    public function getStatut(): Statut {
        return $this->statut;
    }

    public function setStatut(Statut $statut): void {
        $this->statut = $statut;
    }

### Option 3 for nullable enum
class Commande {
    #[ORM\Column(type: "string", enumType: Statut::class, nullable: true)]
    private ?Statut $statut = null;

    public function getStatut(): ?Statut {
        return $this->statut;
    }

    public function setStatut(?Statut $statut): void {
        $this->statut = $statut;
    }
}

// Instanciation de la classe avec un Enum
$commande = new Commande();
echo $commande->getStatut()->name; // Affiche : EnAttente
echo $commande->getStatut()->value; // Affiche : en_attente

```

## 4. Doctine migration

Extrait:
```php
public function up(Schema $schema): void
{
$this->addSql("ALTER TABLE commande ADD statut VARCHAR(25) NOT NULL DEFAULT 'en_attente'");
}
```

### Pour rappel
Les énumérations (Enums) en PHP peuvent implémenter des interfaces, utiliser des traits, mais ne peuvent pas étendre de classes. 
