# API Documentation

## Overview

The Vehicle Service Tracker app uses Firebase as the backend with Firestore for real-time data and local Hive database for offline support.

## Authentication API

### Sign Up
```dart
Future<User?> signUp({
  required String email,
  required String password,
  required String name,
})
```

**Parameters**:
- `email`: User email address
- `password`: User password (min 6 characters)
- `name`: User full name

**Returns**: Firebase User object or null

**Throws**: FirebaseAuthException

**Example**:
```dart
try {
  final user = await firebaseService.signUp(
    email: 'user@example.com',
    password: 'Password123',
    name: 'John Doe',
  );
} on FirebaseAuthException catch (e) {
  print(e.message);
}
```

### Sign In
```dart
Future<User?> signIn({
  required String email,
  required String password,
})
```

**Parameters**:
- `email`: User email address
- `password`: User password

**Returns**: Firebase User object or null

**Example**:
```dart
final user = await firebaseService.signIn(
  email: 'user@example.com',
  password: 'Password123',
);
```

### Sign Out
```dart
Future<void> signOut()
```

**Example**:
```dart
await firebaseService.signOut();
```

## Vehicle Management API

### Add Vehicle
```dart
Future<String> addVehicle({
  required String userId,
  required Vehicle vehicle,
})
```

**Parameters**:
- `userId`: User ID
- `vehicle`: Vehicle object with details

**Returns**: Document ID of created vehicle

**Example**:
```dart
final vehicleId = await firebaseService.addVehicle(
  userId: 'user123',
  vehicle: Vehicle(
    id: 'vehicle123',
    userId: 'user123',
    vehicleName: 'My Car',
    vehicleNumber: 'MH-01-AB-1234',
    model: 'Honda City',
    fuelType: 'Petrol',
    purchaseDate: DateTime.now(),
    createdAt: DateTime.now(),
  ),
);
```

### Get Vehicles
```dart
Future<List<Vehicle>> getVehicles(String userId)
```

**Parameters**:
- `userId`: User ID

**Returns**: List of Vehicle objects

**Example**:
```dart
final vehicles = await firebaseService.getVehicles('user123');
```

### Update Vehicle
```dart
Future<void> updateVehicle({
  required String userId,
  required String vehicleId,
  required Vehicle vehicle,
})
```

**Example**:
```dart
await firebaseService.updateVehicle(
  userId: 'user123',
  vehicleId: 'vehicle123',
  vehicle: updatedVehicle,
);
```

### Delete Vehicle
```dart
Future<void> deleteVehicle({
  required String userId,
  required String vehicleId,
})
```

**Example**:
```dart
await firebaseService.deleteVehicle(
  userId: 'user123',
  vehicleId: 'vehicle123',
);
```

## Service Record API

### Add Service Record
```dart
Future<String> addServiceRecord({
  required String userId,
  required String vehicleId,
  required ServiceRecord record,
})
```

**Parameters**:
- `userId`: User ID
- `vehicleId`: Vehicle ID
- `record`: ServiceRecord object

**Returns**: Document ID of created record

**Example**:
```dart
final recordId = await firebaseService.addServiceRecord(
  userId: 'user123',
  vehicleId: 'vehicle123',
  record: ServiceRecord(
    id: 'service123',
    vehicleId: 'vehicle123',
    serviceType: 'Oil Change',
    serviceDate: DateTime.now(),
    notes: 'Oil change and filter replacement',
    cost: 1500,
    createdAt: DateTime.now(),
  ),
);
```

### Get Service Records
```dart
Future<List<ServiceRecord>> getServiceRecords(
  String userId,
  String vehicleId,
)
```

**Example**:
```dart
final records = await firebaseService.getServiceRecords(
  'user123',
  'vehicle123',
);
```

### Delete Service Record
```dart
Future<void> deleteServiceRecord({
  required String userId,
  required String vehicleId,
  required String recordId,
})
```

## Expense API

### Add Expense
```dart
Future<String> addExpense({
  required String userId,
  required String vehicleId,
  required Expense expense,
})
```

**Example**:
```dart
final expenseId = await firebaseService.addExpense(
  userId: 'user123',
  vehicleId: 'vehicle123',
  expense: Expense(
    id: 'expense123',
    vehicleId: 'vehicle123',
    amount: 2000,
    description: 'Fuel refill',
    expenseDate: DateTime.now(),
    category: 'Fuel',
    createdAt: DateTime.now(),
  ),
);
```

### Get Expenses
```dart
Future<List<Expense>> getExpenses(
  String userId,
  String vehicleId,
)
```

**Example**:
```dart
final expenses = await firebaseService.getExpenses(
  'user123',
  'vehicle123',
);
```

### Delete Expense
```dart
Future<void> deleteExpense({
  required String userId,
  required String vehicleId,
  required String expenseId,
})
```

## Reminder API

### Add Reminder
```dart
Future<String> addReminder({
  required String userId,
  required String vehicleId,
  required Reminder reminder,
})
```

**Example**:
```dart
final reminderId = await firebaseService.addReminder(
  userId: 'user123',
  vehicleId: 'vehicle123',
  reminder: Reminder(
    id: 'reminder123',
    vehicleId: 'vehicle123',
    title: 'Oil Change Due',
    description: 'Change engine oil',
    reminderDate: DateTime.now().add(Duration(days: 7)),
    isRepeating: true,
    repeatInterval: 'monthly',
    isCompleted: false,
    createdAt: DateTime.now(),
  ),
);
```

### Get Reminders
```dart
Future<List<Reminder>> getReminders(
  String userId,
  String vehicleId,
)
```

### Update Reminder
```dart
Future<void> updateReminder({
  required String userId,
  required String vehicleId,
  required String reminderId,
  required Reminder reminder,
})
```

### Delete Reminder
```dart
Future<void> deleteReminder({
  required String userId,
  required String vehicleId,
  required String reminderId,
})
```

## Local Database API

### Save Vehicle Locally
```dart
Future<void> saveVehicle(Vehicle vehicle)
```

### Get All Vehicles
```dart
Future<List<Vehicle>> getAllVehicles()
```

### Delete Vehicle
```dart
Future<void> deleteVehicle(String vehicleId)
```

### Save Service Record
```dart
Future<void> saveServiceRecord(ServiceRecord record)
```

### Get Service Records
```dart
Future<List<ServiceRecord>> getServiceRecords(String vehicleId)
```

### Save Expense
```dart
Future<void> saveExpense(Expense expense)
```

### Get Expenses
```dart
Future<List<Expense>> getExpenses(String vehicleId)
```

## Notification API

### Show Notification
```dart
Future<void> showNotification({
  required int id,
  required String title,
  required String body,
  String? payload,
})
```

**Example**:
```dart
await notificationService.showNotification(
  id: 1,
  title: 'Service Reminder',
  body: 'Your oil change is due',
  payload: 'service_reminder',
);
```

### Schedule Notification
```dart
Future<void> scheduleNotification({
  required int id,
  required String title,
  required String body,
  required DateTime scheduledDate,
  String? payload,
})
```

**Example**:
```dart
await notificationService.scheduleNotification(
  id: 2,
  title: 'Insurance Renewal',
  body: 'Your insurance expires in 7 days',
  scheduledDate: DateTime.now().add(Duration(days: 7)),
);
```

### Schedule Repeating Notification
```dart
Future<void> scheduleRepeatingNotification({
  required int id,
  required String title,
  required String body,
  required DateTime firstScheduledDate,
  required RepeatInterval repeatInterval,
  String? payload,
})
```

## Service Center API

### Get Service Centers
```dart
Future<List<ServiceCenter>> getServiceCenters()
```

**Returns**: List of all service centers

### Get Service Center by ID
```dart
Future<ServiceCenter?> getServiceCenterById(String id)
```

### Search by City
```dart
Future<List<ServiceCenter>> searchByCity(String city)
```

### Search by Service Type
```dart
Future<List<ServiceCenter>> searchByService(String service)
```

### Sort by Rating
```dart
Future<List<ServiceCenter>> sortByRating()
```

## Data Models

### User Model
```dart
class User {
  final String id;
  final String email;
  final String name;
  final String? profileImageUrl;
  final DateTime createdAt;
  final DateTime? updatedAt;
}
```

### Vehicle Model
```dart
class Vehicle {
  final String id;
  final String userId;
  final String vehicleName;
  final String vehicleNumber;
  final String model;
  final String fuelType; // 'Petrol', 'Diesel', 'CNG', etc.
  final DateTime purchaseDate;
  final String? imageUrl;
  final DateTime createdAt;
  final DateTime? updatedAt;
}
```

### ServiceRecord Model
```dart
class ServiceRecord {
  final String id;
  final String vehicleId;
  final String serviceType; // See ServiceRecord.serviceTypes
  final DateTime serviceDate;
  final String notes;
  final double cost;
  final DateTime createdAt;
  final DateTime? updatedAt;
  
  // Available service types:
  static const serviceTypes = [
    'Oil Change', 'General Service', 'Insurance',
    'Maintenance', 'Repair', 'Inspection', 'Other'
  ];
}
```

### Expense Model
```dart
class Expense {
  final String id;
  final String vehicleId;
  final double amount;
  final String description;
  final DateTime expenseDate;
  final String category; // See Expense.categories
  final DateTime createdAt;
  final DateTime? updatedAt;
  
  // Available categories:
  static const categories = [
    'Fuel', 'Maintenance', 'Insurance', 'Repair',
    'Parking', 'Toll', 'Cleaning', 'Other'
  ];
}
```

### Reminder Model
```dart
class Reminder {
  final String id;
  final String vehicleId;
  final String title;
  final String description;
  final DateTime reminderDate;
  final bool isRepeating;
  final String repeatInterval; // 'once', 'weekly', 'monthly', 'yearly'
  final bool isCompleted;
  final DateTime createdAt;
  final DateTime? updatedAt;
}
```

## Error Handling

### Common Exceptions

```dart
try {
  // API call
} on FirebaseAuthException catch (e) {
  // Handle auth errors
  print('Auth Error: ${e.code}');
} on FirebaseException catch (e) {
  // Handle Firebase errors
  print('Firebase Error: ${e.code}');
} catch (e) {
  // Handle generic errors
  print('Error: $e');
}
```

### Error Codes

- `user-not-found`: User doesn't exist
- `wrong-password`: Incorrect password
- `email-already-in-use`: Email already registered
- `weak-password`: Password is too weak
- `invalid-email`: Email format invalid

## Rate Limiting

Currently no rate limiting is implemented. Consider adding:
- Max 10 requests per second per user
- Max 100 requests per day per user

## Pagination

For large datasets, implement pagination:

```dart
Query query = firestore
    .collection('vehicles')
    .limit(10)
    .startAfter([lastDocument]);
```

## Caching

Local caching is handled automatically:
- Firestore data is cached locally
- Hive provides offline access
- Sync happens automatically when online

---

**Last Updated**: 2026-04-02
