# Exporter un fichier CSV volumineux avec Symfony `StreamedResponse`

## Qu'est-ce que `StreamedResponse` ?

Le **`StreamedResponse`** dans Symfony permet d'envoyer des données progressivement au lieu de tout envoyer en une seule fois.  Contrairement à une réponse classique (Response), qui prépare l’intégralité du contenu avant de l’envoyer au client, le StreamedResponse envoie les données par morceaux au fur et à mesure qu’elles sont générées.

## Cela est particulièrement utile pour :

* Exportation de grandes quantités de données : Pour générer des fichiers CSV ou XML trop volumineux pour être stockés en mémoire.

* Flux en temps réel : Pour diffuser des logs ou des mises à jour en direct.

* Génération de contenu dynamique : Pour les rapports ou les fichiers qui se construisent au fur et à mesure.

* Éviter les délais d’expiration : Pour les tâches longues qui risquent de faire expirer la requête.

## Pourquoi utiliser StreamedResponse au lieu de Response ?
* Efficacité mémoire : Pas besoin de charger toutes les données en mémoire.
* Sortie immédiate : Le client commence à recevoir les données instantanément.
* Évite les timeout : Pour les processus longs, cela évite les erreurs de délai d’expiration.

---

## Exemple de code

Voici un exemple de contrôleur Symfony qui utilise `StreamedResponse` pour exporter une liste d'utilisateurs dans un fichier CSV.

```php
<?php

namespace App\Controller;

use Symfony\Component\HttpFoundation\StreamedResponse;
use Symfony\Component\Routing\Annotation\Route;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;

class ExportUtilisateurController extends AbstractController
{
    /**
     * @Route("/export/utilisateurs", name="export_utilisateurs")
     */
    public function exportUtilisateurs()
    {
        $response = new StreamedResponse(function () {
            $handle = fopen('php://output', 'w');

            // Ajout de l'en-tête du fichier CSV
            fputcsv($handle, ['ID', 'Nom', 'Email', 'Date d’inscription']);

            // Simulation de récupération des utilisateurs par lots
            $utilisateurs = $this->getUtilisateursParLots();
            foreach ($utilisateurs as $utilisateur) {
                fputcsv($handle, [$utilisateur['id'], $utilisateur['nom'], $utilisateur['email'], $utilisateur['date_inscription']]);
                // Envoyer les données immédiatement
                flush();
            }

            fclose($handle);
        });

        $response->headers->set('Content-Type', 'text/csv');
        $response->headers->set('Content-Disposition', 'attachment; filename="utilisateurs.csv"');

        return $response;
    }

    private function getUtilisateursParLots()
    {
        // Simulation d’une grande quantité de données avec un générateur
        for ($i = 1; $i <= 1000000; $i++) {
            yield [
                'id' => $i,
                'nom' => "Utilisateur $i",
                'email' => "utilisateur$i@example.com",
                'date_inscription' => date('Y-m-d'),
            ];
        }
    }
}

---

## Exemple sur ManaTime (Module RH)

Export d'un fichier csv avec une grande quantité de données

```php
<?php

namespace App\Controller\User;

use App\DTO\User\RegisterFilterDTO;
use App\Form\User\RegisterFilterType;
use App\Repository\User\RegisterRepository;
use App\Service\Job\CheckService;
use App\Service\User\RegisterExportService;
use Manasoft\CoreBundle\Entity\User\User;
use Psr\Log\LoggerInterface;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\HttpFoundation\StreamedResponse;
use Symfony\Contracts\Translation\TranslatorInterface;

class RegisterController extends AbstractController
{
    public function __construct(
        private readonly CheckService $checkService,
        private readonly RegisterRepository $registerRepository,
        private readonly TranslatorInterface $translator,
        private readonly LoggerInterface $logger,
    ) {}

    public function index(Request $request, int $page = 1): Response
    {
        $this->denyAccessUnlessGranted('ROLE_RH_MT');

        // Get all authorized users (collection of User objects)
        $users = $this->checkService->usersAuthorized(true);

        /** @var User $user */
        $user = $this->getUser();

        $page = $request->query->get('page', 1);

        $filterDTO = new RegisterFilterDTO();

        $form = $this->createForm(RegisterFilterType::class, $filterDTO, [
            'users' => $users,
        ]);

        $form->handleRequest($request);

        if ($form->isSubmitted() && $form->isValid()) {
            $filterDTO = $form->getData();
        }

        // Retrieve registers based on the filters
        $registers = $this->registerRepository->search($filterDTO, $page);

        return $this->render('views/user/read/register/index.html.twig', [
            'registers' => $registers,
            'users' => $users,
            'user' => $user,
            'form' => $form,
            'filter' => $filterDTO,
        ]);
    }

    public function export(RegisterExportService $exportService): Response
    {
        $this->denyAccessUnlessGranted('ROLE_RH_MT');

        try {
            $filename = 'ManaTime-register-export-'.date('Y-m-d').'.csv';

            return new StreamedResponse(function () use ($exportService) {
                $handle = fopen('php://output', 'w+');
                if (false === $handle) {
                    throw new \RuntimeException($this->translator->trans('page.users.register.export.failed'));
                }

                $exportService->fetchAndWriteDataToCsv($handle);

                fclose($handle);
            }, 200, [
                'Content-Type' => 'text/csv; charset=utf-8',
                'Content-Disposition' => 'attachment; filename="'.$filename.'"',
            ]);
        } catch (\Exception $e) {
            $this->logger->error('Export failed: '.$e->getMessage());
            $this->addFlash('error', $this->translator->trans('page.users.register.export.failed'));

            return $this->redirectToRoute('users_register');
        }
    }
}
