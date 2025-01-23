# Les Enums dans Symfony

## Introduction

Les enums (ou "enumerations") sont une fonctionnalité puissante introduite avec PHP 8.1, permettant de définir un ensemble de valeurs possibles pour une variable. Dans Symfony, les enums peuvent être utilisés efficacement pour remplacer des constantes ou des types prédéfinis. Cette page vous guidera à travers leur utilisation et leur intégration dans un projet Symfony.

## Types d'Enums

Il existe deux types principaux d'enums en PHP :

### 1. Enum Pure (Pure Enum)

Une **enum pure** est une énumération simple où chaque cas est simplement un nom symbolique.

#### Exemple :

```php
  enum Status {
      case Pending;
      case Approved;
      case Rejected;
  }

```
### 2. Enum avec valeur (Backed Enum)

Une enum avec valeur est une énumération où chaque cas est associé à une valeur, soit une chaîne de caractères (string), soit un entier (int). Cela est utile lorsque vous devez stocker ou transmettre ces valeurs à l'extérieur, comme dans une base de données.

#### Exemple :

```php
  enum Status: string {
      case Pending = "pending";
      case Approved = "approved";
      case Rejected = "rejected";
  }
```
## Accéder les valeurs ENUM**

```php
enum Status: string {
    case Pending = 'pending';
    case Approved = 'approved';
    case Rejected = 'rejected';
}

echo Status::Pending; // Fatal error: Uncaught Error: Object of class Status could not be converted to string ...
echo Status::Pending->value; // pending
echo Status::Pending->name; // Pending (the name of the case)

```

## Methodes tryFrom et from

```php

$status = Status::from('approved');  // Retourne Status::Approved

$status = Status::from('invalid');  // Lève une exception ValueError

Quand utiliser from ?
Utilisez from lorsque vous êtes certain que la valeur fournie existe dans l'Enum. Cette méthode est idéale si vous souhaitez être averti immédiatement en cas d'erreur.

$status = Status::tryFrom('approved');  // Retourne un objet Status::Approved

$status = Status::tryFrom('invalid');  // Retourne null

Quand utiliser tryFrom ?
Utilisez tryFrom lorsque vous n'êtes pas sûr que la valeur fournie existe dans l'Enum et que vous préférez gérer l'absence de correspondance sans lever une exception. Par exemple, si vous lisez des données externes ou des entrées utilisateur où certaines valeurs peuvent ne pas être valides.

```

## Lois pour le fonctionnement des Enums

Pour garantir le bon fonctionnement des enums dans PHP et Symfony, voici les règles principales à respecter :

### 1. Version PHP minimale
PHP 8.1 ou supérieur est requis pour utiliser les enums.

### 2. Types scalaires
Si vous associez un type (`string`, `int`) à un enum, toutes les valeurs doivent respecter ce type.

### 3. Utilisation de `case`
Chaque valeur d'enum doit être définie avec le mot-clé `case`.

### 4. Nom unique
Chaque valeur d'enum doit avoir un nom unique.

### 5. Compatibilité Doctrine
Si vous utilisez les enums avec Doctrine, assurez-vous d'utiliser le type de colonne `enumType`.

### 6. Traductions
Les clés de traduction doivent correspondre aux noms ou valeurs des enums pour éviter les incohérences.



## Utilisation de l'Enum dans les entités Symfony
Une fois l'Enum définie, vous pouvez l'utiliser dans vos entités pour typifier vos propriétés.

### Exemple : Utilisation de l'Enum Status dans une entité Document

```php

// src/Entity/Document.php
<?php

namespace App\Entity;

use App\Enum\Status;
use Doctrine\ORM\Mapping as ORM;

class Document
{
    /**
     * @ORM\Column(type="string")
     */
    private Status $status;

    public function getStatus(): Status
    {
        return $this->status;
    }

    public function setStatus(Status $status): self
    {
        $this->status = $status;
        return $this;
    }
}

```

## Manipuler les Enums dans les formulaires Symfony
Lorsque vous utilisez un Enum dans un formulaire Symfony, il est nécessaire de le rendre sous forme de champ de formulaire approprié.

## Exemple : Champ de formulaire pour sélectionner un statut de document

```php

class DocumentType extends AbstractType
{
    public function buildForm(FormBuilderInterface $builder, array $options)
    {
        $builder
            ->add('status', ChoiceType::class, [
                'choices' => [
                    'Pending' => Status::Pending->value,
                    'Approved' => Status::Approved->value,
                    'Rejected' => Status::Rejected->value,
                ],
                'label' => 'Status',
            ]);
        
        // Another way is using EnumType
        $builder->add('status', EnumType::class,
                ['class' => Status::class]
             );

    }


```


## Création de l'Enum `Status` traduisible

En PHP 8.1+, vous pouvez créer des Enums et les rendre traduisibles en implémentant l'interface `TranslatableInterface`. Voici un exemple d'Enum `Status` pour gérer le statut d'un objet avec des traductions personnalisées.

### Exemple : Enum `Status` implémentant `TranslatableInterface`

```php
// src/Enum/Status.php
<?php

namespace App\Enum;

use Symfony\Contracts\Translation\TranslatableInterface;
use Symfony\Contracts\Translation\TranslatorInterface;

enum Status: string implements TranslatableInterface
{
    case Pending = 'pending';
    case Approved = 'approved';
    case Rejected = 'rejected';

    public function trans(TranslatorInterface $translator, ?string $locale = null): string
    {
        // Traduire l'enum en utilisant son nom (Pending, Approved ou Rejected)
        return $translator->trans($this->name, locale: $locale);

        // Traduire l'enum avec des labels personnalisés
        return match ($this) {
            self::Pending  => $translator->trans('status.pending.label', locale: $locale),
            self::Approved => $translator->trans('status.approved.label', locale: $locale),
            self::Rejected => $translator->trans('status.rejected.label', locale: $locale),
        };
    }
}

```

### Dans un controlleur
```php

// src/Controller/OrderController.php
<?php

namespace App\Controller;

use App\Enum\Status;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Contracts\Translation\TranslatorInterface;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Annotation\Route;

class OrderController extends AbstractController
{
    #[Route('/order/{status}', name: 'order_show')]
    public function show(string $status, TranslatorInterface $translator): Response
    {
        $orderStatus = Status::from($status); // Crée un objet Status à partir du texte

        // Traduire la valeur de l'Enum
        $translatedStatus = $orderStatus->trans($translator);

        return new Response(
            "<html><body>Order status: $translatedStatus</body></html>"
        );
    }
}


```

## Pourquoi utiliser les enums ?

### 1. Lisibilité accrue : Les enums rendent le code plus lisible et maintenable.

### 2. Validation des valeurs : Elles garantissent que seules des valeurs prédéfinies sont utilisées.

### 3. Organisation : Remplacent des collections de constantes ou de chaînes magiques.


## Limitations

Bien que les Enums offrent de nombreuses fonctionnalités utiles, ils ont aussi plusieurs limitations :

### 1. Pas d'héritage entre Enums.
### 2. Pas de propriétés ou méthodes d'instance.
### 3. Pas de modification des valeurs une fois définies.
### 4. Pas de création d'objets ou d'instances d'Enum.
### 5. Pas de compatibilité avec les traits.
### 6. Pas de types complexes comme les objets ou tableaux dans les cases.
