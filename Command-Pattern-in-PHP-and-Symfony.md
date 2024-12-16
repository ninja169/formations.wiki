# Le Patron de Conception Command en PHP et Symfony

## 📌 Introduction

Le **patron de conception Command** (ou **Command Pattern**) est un patron de comportement qui encapsule une requête en tant qu'objet. Cela permet de **paramétrer**, **mettre en file d'attente**, **journaliser** ou **annuler** des requêtes. Dans Symfony, le Command Pattern est souvent utilisé pour créer du code **réutilisable** et **maintenable**, en particulier pour les commandes de console et la logique découplée.

Cette page explore le Command Pattern en PHP et Symfony, ses avantages, ses inconvénients, et les cas d'utilisation appropriés.

---

## 📖 Qu'est-ce que le Command Pattern ?

Le Command Pattern transforme une requête en un **objet autonome** qui contient toutes les informations nécessaires pour exécuter une action. Cela permet de **découpler** l'émetteur (l'invocateur) de l'objet qui effectue l'action (le récepteur).

### 📋 Structure de base

1. **Interface Command** : Déclare une méthode `execute()`.
2. **Commande Concrète** : Implémente la méthode `execute()` et lie un récepteur.
3. **Invocateur** : Appelle la méthode `execute()` de la commande.
4. **Récepteur** : Effectue le travail réel.

### 🧩 Exemple en PHP

```php
// Interface Command
interface Command {
    public function execute();
}

// Récepteur
class Lumiere {
    public function allumer() {
        echo "La lumière est allumée.";
    }

    public function eteindre() {
        echo "La lumière est éteinte.";
    }
}

// Commande Concrète
class AllumerLumiereCommande implements Command {
    private $lumiere;

    public function __construct(Lumiere $lumiere) {
        $this->lumiere = $lumiere;
    }

    public function execute() {
        $this->lumiere->allumer();
    }
}

// Invocateur
class Telecommande {
    private $commande;

    public function setCommande(Command $commande) {
        $this->commande = $commande;
    }

    public function appuyerBouton() {
        $this->commande->execute();
    }
}

// Utilisation
$lumiere = new Lumiere();
$commandeAllumer = new AllumerLumiereCommande($lumiere);
$telecommande = new Telecommande();

$telecommande->setCommande($commandeAllumer);
$telecommande->appuyerBouton(); // Sortie : La lumière est allumée.


## 🛠️ Le Command Pattern dans Symfony

Symfony utilise le Command Pattern avec son **composant Console**. La création de commandes personnalisées permet d'encapsuler la logique dans des tâches réutilisables.

### 🚀 Exemple de Commande Symfony

1. **Créer la classe de commande :**

   ```php
   // src/Command/EnvoyerEmailCommand.php

   namespace App\Command;

   use Symfony\Component\Console\Command\Command;
   use Symfony\Component\Console\Input\InputInterface;
   use Symfony\Component\Console\Output\OutputInterface;

   class EnvoyerEmailCommand extends Command {
       protected static $defaultName = 'app:envoyer-email';

       protected function configure() {
           $this->setDescription('Envoie une notification par email.');
       }

       protected function execute(InputInterface $input, OutputInterface $output): int {
           $output->writeln('Email envoyé avec succès !');
           return Command::SUCCESS;
       }
   }


2. **Enregistrer la commande :**
# config/services.yaml

services:
    App\Command\EnvoyerEmailCommand:
        tags: ['console.command']


3. ** Executer la commande :**

php bin/console app:envoyer-email


## ✅ Avantages du Command Pattern

- **Découplage** : Sépare l'invocateur de l'objet qui effectue l'action.
- **Annulation** : Facilite l'implémentation d'opérations annulables (*undo/redo*).
- **Simplification** : Encapsule des opérations complexes dans des objets de commande simples.
- **File d'attente et journalisation** : Possibilité de mettre en file d'attente ou de journaliser les commandes.
- **Extensibilité** : Ajouter de nouvelles commandes n'affecte pas le code existant (principe ouvert/fermé).

## ❌ Inconvénients du Command Pattern

- **Complexité accrue** : Ajoute du code supplémentaire pour chaque commande.
- **Surcharge mémoire** : Peut consommer plus de mémoire si de nombreuses commandes sont stockées.
- **Sur-ingénierie** : Peut être excessif pour des tâches simples.

---

## 📆 Quand utiliser le Command Pattern ?

- **Planification de tâches** : Pour mettre en file d'attente ou planifier des tâches.
- **Annulation d'opérations** : Pour des opérations nécessitant un mécanisme d'*undo/redo*.
- **Découplage** : Lorsque l'invocateur et le récepteur doivent être indépendants.
- **Commandes Console Symfony** : Pour créer des tâches CLI réutilisables.
- **Journalisation et audit** : Pour garder un historique des actions effectuées.


