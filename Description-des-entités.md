# Entités du bot

## Entités de commande de pizza

- PizzaOrder
  - PizzaOrder.Pizza
      - Pizza.Quantity
      - Pizza.Type 
      - Pizza.Size
      - Pizza.ToppingModifiers
        - Topping
        - Modifier 
    - PizzaOrder.SideDish
      - SideDish.Quantity 
      - SideDish.SideProduct
      - SideDish.Format
- PizzaOrder.Notes
- PizzaOrder.OrderType
- PizzaOrder.DeliveryAddress
- PizzaOrder.Cost
- PizzaOrder.OrderNumber
  
## Entités de réservation de places

- Reservation.Time
- Reservation.Location
- Reservation.NumberOfPlaces
- Reservation.ReservationNumber
- Reservation.Client
  - Client.PhoneNumber
  - Client.Name
- Reservation.Specification
- Reservation.Notes

## Entités de récolte d'opinion
- BotOpinion.Note
- BotOpinion.Comment