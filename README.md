# Hibernate02 - Entity Mapping & H2 Database Demo

A Java and Hibernate ORM project demonstrating core JPA/Hibernate annotations, embedded objects, sequence-based ID generation, and an in-memory **H2 database** with a live web console.

## Features
- **Entity & Table Mapping:** Maps the `Employee` class to the `Employee_value` table using `@Entity` and `@Table`.
- **Value Object Embedding:** Uses `@Embeddable` (`Address`) and `@Embedded` inside `Employee` to store address fields (`street`, `city`, `pinCode`) in the same database table.
- **Primary Key Generation:** Auto-generates IDs using `@GeneratedValue(strategy = GenerationType.SEQUENCE)`.
- **Column Customization:** Renames columns and sets lengths with `@Column` (e.g., `employee_name`, `cmp_name`, `LoginZone`, `emp_city`, `emp_pinCode`).
- **Transient Fields:** Excludes sensitive/temporary fields (`emailId`, `contactNumber`) from database persistence using `@Transient`.
- **In-Memory H2 Database:** Runs on `jdbc:h2:mem:studentdb` with the H2 web server started automatically on port **8083**.
- **Boilerplate Reduction:** Uses **Project Lombok** (`@Data`) for automatic getters, setters, and utility methods.

## Tech Stack
- **Language:** Java
- **ORM Framework:** Hibernate (Jakarta Persistence)
- **Database:** H2 In-Memory Database
- **Utilities:** Project Lombok
- **IDE:** Eclipse IDE

- ## How to Run
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Utkarsh-FSD/student-management-system-hibernate.git](https://github.com/Utkarsh-FSD/student-management-system-hibernate.git)
