```Mermaid
erDiagram
	direction LR
	User {
		UUID id PK ""  
		EmailStr email  ""  
		string user_name  ""  
		string hashed_password  ""  
		UUID location_id FK ""  
		int points  ""  
		float cash  ""  
		bool has_license  ""  
	}

	Car {
		UUID id PK ""  
		UUID owner_id FK ""  
		int n_seats  ""  
		string model  ""  
		string brand  ""  
		string license_plate  ""  
	}

	Ride {
		UUID id PK ""  
		UUID driver_id FK ""  
		UUID car_id FK ""  
		UUID start_location_id FK ""  
		UUID end_location_id FK ""  
		int n_codrives  ""  
		int max_n_codrives  ""  
		date departure_date  ""  
		time departure_time  ""  
		bool completed  ""  
	}

	Codrive {
		UUID id PK ""  
		UUID user_id FK ""  
		UUID ride_id FK ""  
		UUID location_id FK ""  
		int n_passengers  ""  
		bool accepted  ""  
		bool paid  ""  
	}

	Location {
		UUID id PK ""  
		string country  ""  
		string postal_code  ""  
		string city  ""  
		string street  ""  
		float latitude  ""  
		float longitude  ""  
	}

	Rating {
		UUID id PK ""  
		UUID user_id FK ""  
		UUID rater_id FK ""  
		int rating_value  ""  
	}

	Bonus {
		UUID id PK ""  
		string name  ""  
		int cost  ""  
	}

	UserBonusLink {
		int id PK ""  
		UUID user_id FK ""  
		UUID bonus_id FK ""  
		datetime redemption_time  ""  
	}

	User||--o{Car:"owns"
	User||--o{Ride:"drives"
	User||--o{Codrive:"requests"
	User}o--||Location:"lives at (optional)"
	Ride}o--||Car:"uses"
	Ride||--o{Codrive:"includes"
	Ride}o--||Location:"starts at"
	Ride}o--||Location:"ends at"
	Codrive}o--||Location:"picks up at"
	Rating}o--||User:"rates"
	Rating}o--||User:"is given by"
	User||--o{UserBonusLink:"link"
	Bonus||--o{UserBonusLink:"link"
```