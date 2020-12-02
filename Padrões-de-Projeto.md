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