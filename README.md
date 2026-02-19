# feuz
 public static void main(String[] args) {

        int choix;

        do {
            System.out.println("\n===== MENU PRINCIPAL =====");
            System.out.println("1. Ajouter");
            System.out.println("2. Lister");
            System.out.println("3. Rechercher");
            System.out.println("4. Supprimer");
            System.out.println("5. Quitter");
            System.out.print("Choix : ");
            choix = sc.nextInt();

            switch (choix) {
                case 1: ajouter(); break;
                case 2: lister(); break;
                case 3: rechercher(); break;
                case 4: supprimer(); break;
                case 5: System.out.println("Au revoir !");
                        break;
                default: System.out.println("Choix invalide !");
            }

        } while (choix != 5);
    }
