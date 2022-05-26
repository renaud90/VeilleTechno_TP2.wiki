# Entités du bot

## Entités de commande de pizza

- PizzaOrder
  - PizzaOrder.Pizza
      - Pizza.Quantity
      - Pizza.Type 
      - Pizza.Size
      - Pizza.Crust
      - Pizza.ToppingModifiers
        - Topping
        - Modifier 
  - PizzaOrder.SideDish
      - SideDish.Quantity 
      - SideDish.Product
      - SideDish.Format
- PizzaOrder.Notes
- PizzaOrder.OrderType
- PizzaOrder.DeliveryAddress
  
## Entités de réservation de places

- Reservation
  - Reservation.Time
  - Reservation.Location
  - Reservation.NumberOfPlaces
  - Reservation.ReservationNumber
  - Reservation.Client
    - Client.PhoneNumber
    - Client.Name
  - Reservation.Notes

## Entités de récolte d'opinion

- BotOpinion.Note
- BotOpinion.Comment