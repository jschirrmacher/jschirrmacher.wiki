# Objectifying mappings

When data needs to be processed, a very common part is mapping from one data structure to another. Importing files, getting events from a messaging system like Kafka, or sending events to it, persisting data in a database, providing data in a REST API, and so on.

In TypeScript, the typical pattern is like this:

```ts
interface Person {
  firstName: string;
  lastName: string;
  birthDate: Date;
  addresses: StreetAddress[];
}

interface StreetAddress {
  street: string;
  city: string;
  country: string;
}

interface AddressbookEntry {
  name: string;
  givenName: string;
  age: number;
  streetName: string;
  city: string;
}

const secsPerYear = 31558432.538649596;

function toAddressbookEntry(person: Person): AddressbookEntry[] {
  return person.addresses.map((address) => ({
    name: person.lastName,
    givenName: person.firstName,
    age: Math.floor((Date.now() - person.birthDate.getDate()) / secsPerYear / 1000),
    streetName: address.street,
    city: address.city,
  }));
}

const persons: Person[] = [
  {
    firstName: "Joachim",
    lastName: "Schirrmacher",
    birthDate: new Date("1964-06-22"),
    addresses: [
      { street: "Home Street 42", city: "Frankfurt am Main", country: "Germany" },
      { street: "Holidy Home Street 51", city: "Malaga", country: "Spain" },
    ],
  },
  {
    firstName: "Joan",
    lastName: "Doe",
    birthDate: new Date("1995-02-23"),
    addresses: [{ street: "Home Street 24", city: "Heidelberg", country: "Germany" }],
  },
];

const addressbookEntries = persons.flatMap(toAddressbookEntry);
```

This might not be too realistic, and the calculation of the age is not actually exact, but I hope it shows a couple of edge cases.

The mapping function directly assigns values from the source data structure to a new object literal. Sub objects with a greater cardinality can be mapped by an additional mapping function which might be inlined in a lambda like in this example, but could also be outsourced to a named function. And even calculations can be done directly like with the age.

In Java, you would need to define classes for each of the objects instead of interfaces. You then could create a new `AddressbookEntry` object and assign each value just like in TypeScript. But you can also use the `Builder` pattern in conjunction with the [`fluent` interface](optional-and-default#fluent-interface), provided by Lombok:

```java
package com.example.demo;

import java.time.LocalDate;
import java.time.Period;
import java.util.List;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;

@Builder
@Data
@AllArgsConstructor
class Person {
  private String firstName;
  private String lastName;
  private LocalDate birthDate;
  private List<StreetAddress> addresses;
}

@Builder
@Data
@AllArgsConstructor
class StreetAddress {
  private String street;
  private String city;
  private String country;
}

@Builder
@Data
class AddressbookEntry {
  private String name;
  private String givenName;
  private Integer age;
  private String streetName;
  private String city;
}

public class MappingExample {
  private static List<AddressbookEntry> toAddressbookEntry(Person person) {
    return person.getAddresses().stream().map((StreetAddress address) -> AddressbookEntry.builder()
        .name(person.getLastName())
        .givenName(person.getFirstName())
        .age(Period.between(person.getBirthDate(), LocalDate.now()).getYears())
        .streetName(address.getStreet())
        .city(address.getCity())
        .build()).toList();
  }

  static void main() {
    var persons = List.of(
        new Person(
            "Joachim",
            "Schirrmacher",
            LocalDate.parse("1964-06-22"),
            List.of(
                new StreetAddress("Home Street 42", "Frankfurt am Main", "Germany"),
                new StreetAddress("Holidy Home Street 51", "Malaga", "Spain"))),
        new Person(
            "Joan",
            "Doe",
            LocalDate.parse("1995-02-23"),
            List.of(new StreetAddress("Home Street 24", "Heidelberg", "Germany"))));

    var addressbookEntries = persons.stream().flatMap(person -> toAddressbookEntry(person).stream()).toList();
  }
}

```

In Java you could also use the [MapStruct code generator](https://mapstruct.org/). It allows to generate the mapping function without assingment of values in cases when many of the properties have the same name. However, if the classes use mostly different names, the advantage is reduced due to the fact, that you need to explicitly define the mappings nevertheless:

```java
package com.example.demo;

import java.time.LocalDate;
import java.time.Period;

import org.mapstruct.Mapper;
import org.mapstruct.Mapping;

@Mapper
public interface AddressbookMapper {
    default Integer calculateAge(LocalDate birthDate) {
        return Period.between(birthDate, LocalDate.now()).getYears();
    }

    @Mapping(source = "firstName", target = "name")
    @Mapping(source = "firstName", target = "givenName")
    @Mapping(source = "birthDate", target = "age", qualifiedByName = "calculateAge")
    @Mapping(target = "streetName", source = "addresses.street")
    @Mapping(target = "city", source = "addresses.city")
    @Mapping(target = "country", source = "addresses.country")
    AddressbookEntry personAddressToAddressbookEntry(Person person, StreetAddress address);
}
```

The resulting mapper is not really easier to define or even easier to read. So, in my opinion at least, `MapStruct` is only useful in cases when either

- you need only a few properties with differing names, or
- the object structure to get data from is quite complex.

[Back to the Java Journey](A-journey-from-TypeScript-to-Java)
