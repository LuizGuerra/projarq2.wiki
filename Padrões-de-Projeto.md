## Singleton Pattern
#### Singleton é um (anti-)padrão de projeto de software (do inglês Design Pattern). Este padrão garante a existência de apenas uma instância de uma classe, mantendo um ponto global de acesso ao seu objeto.<p>
#### A class ShoppingCartSingleton garante que só seja criada uma instância do carrinho

final public class ShoppingCartSingleton {

    private Map<Item, Integer> items;

    private static ShoppingCartSingleton shared;

    private ShoppingCartSingleton() {
        this.items = new HashMap<>();
    }

    public static ShoppingCartSingleton synchronised() {
        if (shared == null) {
            shared = new ShoppingCartSingleton();
        }
        return shared;
    }

    public void addItem(Item item, int amount) {
        if (items.containsKey(item)) {
            items.put(item, items.get(item) + amount);
        } else {
            items.put(item, amount);
        }
    }

    public Boolean remove(Item item) {
        return items.remove(item) != null;
    }

    public void addFrom(Ecommerce ecommerce) {
        System.out.println("Adding items from " + ecommerce.getName());
        Map<String, Integer> map = ecommerce.getOrders();
        int counter = 0;
        for (String item : map.keySet()) {
            if (items.keySet().stream().anyMatch( a -> a.getName().equals(item))) {
                continue;
            }
            Item product = ecommerce.asItem(item);
            if (product == null) {
                System.out.println("Failed to add " + item + ".");
            } else {
                counter++;
                System.out.println("Adding product named " + item + ".");
                items.put(product, map.get(item));
            }
        }
        System.out.println("Added a total of " + counter + " items.");
    }

# Facade pattern
#### O Padrão Facade é do tipo estrutural . É usado quando um sistema é muito complexo ou difícil de entender, já que possui um grande número de classes independentes ou se trechos de código fonte estão indisponíveis. Este padrão esconde as complexidades de um sistema maior e provê uma interface simplificada ao cliente. Tipicamente envolve uma única classe responsável por englobar uma série de membros requeridos pelo cliente. Estes membros acessam o sistema em nome do Facade e escondem os detalhes de implementação.

#### As classes  EcommercesFacade, Facade, NetworkFacade e ViewFacade implementam o padrão

public class EcommercesFacade {
    private Set<Ecommerce> ecommerces;
    private Set<User> connections;

    public EcommercesFacade() {
        ecommerces = new HashSet<>();
        connections = new HashSet<>();
    }

    public boolean asAny(Ecommerce ecommerce) {
        return ecommerces.stream().anyMatch(e -> e.equals(ecommerce));
    }

    public boolean asAny(User user) {
        return connections.stream().anyMatch(u -> u.equals(user));
    }

    public boolean addConnection(User user) {
        if (user == null) { return false; }
        return connections.add(user);
    }

    public boolean addEcommerce(Ecommerce ecommerce) {
        if (ecommerce == null) { return false; }
        return ecommerces.add(ecommerce);
    }

    public Ecommerce removeEcommerce(String store) {
        for (Ecommerce e : ecommerces) {
            if (e.getName().equals(store)) {
                if (ecommerces.remove(e)) {
                    return e;
                } else {
                    return null;
                }

public class Facade {

    private EcommercesFacade ecommercesFacade;
    private ViewFacade viewFacade;
    private NetworkFacade networkFacade;

    public Facade() {
        networkFacade = new NetworkFacade();
        ecommercesFacade = new EcommercesFacade();
        viewFacade = new ViewFacade();
    }

    public void loadOptions() {
        viewFacade.view.loadOptions();
    }

    public void connectToEcommerce(User user) {
        if (ecommercesFacade.asAny(user)) {
            print("Already connected to this ecommerce");
        }
        ConnectionStatus status = networkFacade.tryLogIn(user);
        viewFacade.ecommerceConnection(user.ecommerce, status);
        if (status == ConnectionStatus.successful) {
            ecommercesFacade.addConnection(user);
            updateEcommerces();
        }
    }

    public void removeEcommerce() {
        if (ecommercesFacade.getEcommerces().isEmpty()) {
            print("You are not connected to any store.");
            return;
        }
        String store = InputManager.selectFromList(
                "Select a store to be removed:",
                ecommercesFacade.ecommercesNamesList()
        );
        if (store == null) {
            print("Exiting");
            return;
        }
        Ecommerce e = ecommercesFacade.removeEcommerce(store);
        if (e != null && ecommercesFacade.removeLogIn(store) != null) {
            print("e-commerce removed successfully!");
            ShoppingCartSingleton.synchronised().removeFrom(e);
        } else {
            print("There was a problem removing the e-commerce");
        }
    }

    public void showAllEcommerces() {
        if (ecommercesFacade.getEcommerces().isEmpty()) {
            print("You are not connected to any store yet.");
            return;
        }
        print("Showing all connected e-commerces");
        viewFacade.print(ecommercesFacade.ecommercesNamesArray());
    }

    public void updateEcommerceInformation() {
//        print("Select a ecommerce to update:");
//        AtomicInteger aux = new AtomicInteger(1);
//        view.printArray(connections.stream().map(a -> "" + (aux.getAndIncrement()) + ". " + a.ecommerce).toArray());
//        System.out.println(aux + ". Exit");
//        int flag = InputManager.decisionBranch();
        print("Updating ecommerce information...");
        updateEcommerces();
        print("Update completed.");
        ecommercesFacade.getEcommerces().forEach(ShoppingCartSingleton.synchronised()::addFrom);
    }

    public void checkOrdersByEcommerce() {
        if (ecommercesFacade.getEcommerces().isEmpty()) {
            print("No connected store yet!");
            return;
        }
        print("Select a ecommerce to check your orders:");
        String selected = InputManager.selectFromList(
                "Select a ecommerce to check your orders:",
                ecommercesFacade.ecommercesNamesList()
        );
        if (selected == null) { return; }
        Ecommerce e = ecommercesFacade.fromString(selected);
        if (e == null) { return; }
        viewFacade.print(e.getOrders().keySet()
                .stream()
                .map(a -> a + ": " + e.getOrders().get(a) + " units.")
                .toArray());
    }

    public void showAllOrders() {
        Object[] array = ShoppingCartSingleton.synchronised().asArray();
        if (array.length == 0) {
            print("You don't have any registered order");
            return;
        }
        viewFacade.print(ShoppingCartSingleton.synchronised().asArray());
    }

    public void updateEcommerces() {
        ecommercesFacade.update(networkFacade.fetchEcommerces());
    }

    public void print(String message) {
        viewFacade.print(message);
    }
}

public class NetworkFacade {

    public ConnectionStatus tryLogIn(User user) {
        return Network.tryLogIn(user);
    }

    public List<Ecommerce> fetchEcommerces() {
        return Network.fetchEcommerces();
    }

    public List<User> fetchUsers() {
        return Network.fetchUsers();
    }

}

public class ViewFacade {
    final View view;

    public ViewFacade() {
        this.view = new View();
    }

    public void ecommerceConnection(String ecommerce, ConnectionStatus connectionStatus) {
        view.ecommerceConnection(ecommerce, connectionStatus);
    }

    public void print(Object[] objects) {
        view.printArray(objects);
    }

    public void print(String message) {
        view.printMessage(message);
    }
}

