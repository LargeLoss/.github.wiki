# Réduire le temps de recherche vs Prise de décision à haut risque
Notre offre vise à exploiter les technologies avancées pour renforcer l'expertise en règlement des sinistres.

Elle combine des mécanismes de recherche et d'extraction haute précision avec du raisonnement automatisé, révélant la structure des données et maximisant l'actif le plus précieux d'une organisation : son savoir-faire collectif.

## La Vision
Libérer du temps pour les experts et leurs équipes afin qu'ils puissent se concentrer, dans la gestion de leurs dossiers, sur les détails et les prises de décision que seuls les humains peuvent réaliser.

Conçue pour complèter l'expertise humaine, la plateforme agit comme un assistant technique puissant. Elle conserve une mémoire infinie de toutes les données mises à disposition dans les dossiers passés, présents et à l'échelle de l'entreprise. Elle extrait rapidement les informations clés, les faits décisionnels, les chiffres, les plans et les rapports, fournissant les preuves concrètes nécessaires pour étayer chaque décision d'indemnisation.

Des décennies d'antécédents de polices d'assurance, de repères d'ingénierie et de normes sectorielles deviennent instantanément accessibles aux experts et à leurs collaborateurs.

## Fonctionnalités clés de la plateforme
* Recherche d'information instantanée : Accédez en quelques secondes à des milliers de pages de libellés de polices complexes (MAR 91, WELCAR 2001, Règles P&I), de normes de sociétés de classification et de schémas techniques.
* Chaînes de raisonnement transparentes : Examinez des analyses logiques étape par étape et entièrement sourcées pour l'étude de couverture, la répartition des franchises et les recours en subrogation.
* Rapports simplifiés : Générez des rapports structurés et détaillés qui réduisent le travail administratif tout en maintenant une rigueur et une traçabilité totales.
* Préservation du savoir : Capturez et organisez des décennies de mémoire institutionnelle, garantissant que votre expertise reste sécurisée, cohérente et immédiatement accessible pour chaque sinistre complexe.

# Règlement des grands sinistres : Périmètre de l'expert & des parties prenantes
Ce schéma définit les personnes – les **ACTEURS** – qui interagissent avec l'outil tout au long de la vie d'une réclamation d'assurance.

## Les Personnes (Acteurs)
**Expert en grands sinistres :** L'expert qui dirige l'enquête sur le sinistre et utilise le système.

**Underwriter (Souscripteur) :** Les assureurs qui reçoivent le rapport final pour vérifier la couverture et les versements.

**Assuré / Réclamant :** L'entité qui estime avoir un droit à indemnisation au titre de la police et qui a subi un préjudice.

## Périmètre de l'expert & des parties prenantes
```mermaid
flowchart LR
    %% Human Actors
    LA["🧑‍💼 Expert en grands sinistres"]
    UW["🏛️ Underwriters"]
    CL["🚢 Assuré / Réclamant"]

    %% System Use Cases
    subgraph System ["Périmètre de la plateforme de connaissances"]
        UC1("(Téléverser & indexer les dossiers de sinistre)")
        UC2("(Consulter les précédents historiques)")
        UC3("(Analyser le libellé des polices)")
        UC4("(Rechercher la cause profonde)")
        UC5("(Calculer l'indemnité)")
        UC6("(Générer un rapport auditable)")
    end

    %% Interactions
    LA --> UC1
    LA --> UC2
    LA --> UC3
    LA --> UC4
    LA --> UC5
    LA --> UC6

    UC6 --> UW
    LA --> CL