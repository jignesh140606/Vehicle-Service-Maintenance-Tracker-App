# Development Guide

## Project Architecture

This project follows **Clean Architecture** with **MVVM** pattern:

```
lib/
├── models/          # Data models (entities)
├── services/        # Business logic (Firebase, Local DB, Notifications)
├── providers/       # State management (ViewModel/ChangeNotifier)
├── screens/         # UI screens (Views)
├── widgets/         # Reusable widgets
├── utils/          # Utilities (Colors, Constants, Theme)
└── main.dart       # Entry point
```

## Code Organization

### Models (`lib/models/`)
- Define data structures
- Include `toMap()` and `fromMap()` for serialization
- Include `copyWith()` for immutability

**Example**:
```dart
class Vehicle {
  final String id;
  final String vehicleName;
  // ... other fields
  
  Vehicle({required this.id, required this.vehicleName});
  
  Map<String, dynamic> toMap() => {...};
  factory Vehicle.fromMap(Map<String, dynamic> map) => ...;
  Vehicle copyWith({...}) => ...;
}
```

### Services (`lib/services/`)
- Handle external dependencies (Firebase, APIs)
- Single responsibility principle
- Static methods for singleton pattern

**Available Services**:
- `FirebaseService` - Firebase operations
- `LocalDatabaseService` - Hive local storage
- `NotificationService` - Local notifications
- `ServiceCenterService` - Mock service centers data

### Providers (`lib/providers/`)
- Manage application state
- Extend `ChangeNotifier` for reactive updates
- Handle data from services

**Available Providers**:
- `AuthProvider` - Authentication state
- `VehicleProvider` - Vehicle management
- `ServiceRecordProvider` - Service records
- `ExpenseProvider` - Expense tracking
- `ReminderProvider` - Reminders

### Screens (`lib/screens/`)
- UI implementation
- Consume providers using `Consumer` widgets
- Handle navigation

**Available Screens**:
- `SplashScreen` - App branding
- `LoginScreen` - User authentication
- `RegisterScreen` - Account creation
- `DashboardScreen` - Home/vehicle list
- `AddVehicleScreen` - Add/edit vehicle
- `VehicleDetailScreen` - Vehicle details with tabs
- `AddServiceScreen` - Add service record
- `AnalyticsScreen` - Charts and statistics
- `ProfileScreen` - User profile

### Widgets (`lib/widgets/`)
- Reusable UI components
- Keep widgets small and focused
- Use composition over inheritance

**Available Widgets**:
- `CustomTextField` - Text input field
- `CustomElevatedButton` - Primary button
- `LoadingWidget` - Loading indicator
- `ErrorWidget` - Error display
- `VehicleCard` - Vehicle list item

## State Management Pattern

### Using Provider

```dart
// Read state
final authProvider = context.read<AuthProvider>();

// Listen to changes
Consumer<AuthProvider>(
  builder: (context, authProvider, _) {
    return Text(authProvider.currentUser?.name ?? 'Guest');
  },
)

// Multiple providers
Consumer3<AuthProvider, VehicleProvider, ExpenseProvider>(
  builder: (context, auth, vehicle, expense, _) {
    // ...
  },
)
```

## Firebase Integration

### Real-time Database Operations

```dart
// Read data
final vehicles = await firebaseService.getVehicles(userId);

// Write data
await firebaseService.addVehicle(userId: userId, vehicle: vehicle);

// Update data
await firebaseService.updateVehicle(userId: userId, vehicleId: vehicleId, vehicle: vehicle);

// Delete data
await firebaseService.deleteVehicle(userId: userId, vehicleId: vehicleId);
```

## Local Storage (Hive)

### Persist Data Locally

```dart
// Save
await localDatabaseService.saveVehicle(vehicle);

// Retrieve
final vehicles = await localDatabaseService.getAllVehicles();

// Delete
await localDatabaseService.deleteVehicle(vehicleId);
```

## Notifications

### Schedule Local Notifications

```dart
// Simple notification
await notificationService.showNotification(
  id: 1,
  title: 'Title',
  body: 'Body',
);

// Scheduled notification
await notificationService.scheduleNotification(
  id: 2,
  title: 'Title',
  body: 'Body',
  scheduledDate: DateTime.now().add(Duration(hours: 1)),
);
```

## Adding New Features

### Step-by-Step Guide

#### 1. Create Model (if needed)
```dart
// lib/models/new_model.dart
class NewModel {
  // ... fields and methods
}
```

#### 2. Create Service (if needed)
```dart
// lib/services/new_service.dart
class NewService {
  // Business logic
}
```

#### 3. Create Provider
```dart
// lib/providers/new_provider.dart
class NewProvider extends ChangeNotifier {
  // State management
}
```

#### 4. Add to MultiProvider
```dart
// lib/main.dart
MultiProvider(
  providers: [
    ChangeNotifierProvider(create: (_) => NewProvider()),
  ],
)
```

#### 5. Create Screen
```dart
// lib/screens/new_screen.dart
class NewScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Consumer<NewProvider>(
      builder: (context, provider, _) {
        // UI
      },
    );
  }
}
```

#### 6. Add Route
```dart
// lib/utils/app_constants.dart
static const String newRoute = '/new';

// lib/main.dart
routes: {
  AppConstants.newRoute: (context) => const NewScreen(),
}
```

## Testing

### Unit Tests

```dart
// test/providers/auth_provider_test.dart
void main() {
  group('AuthProvider', () {
    late AuthProvider authProvider;

    setUp(() {
      authProvider = AuthProvider();
    });

    test('sign in updates user', () async {
      // Test sign in
    });
  });
}
```

### Widget Tests

```dart
// test/screens/login_screen_test.dart
void main() {
  testWidgets('Login screen renders', (WidgetTester tester) async {
    await tester.pumpWidget(const MyApp());
    expect(find.byType(LoginScreen), findsOneWidget);
  });
}
```

## Performance Tips

1. **Use const constructors** where possible
2. **Lazy load** data with pagination
3. **Cache** frequently accessed data locally
4. **Use SingleChildScrollView** cautiously
5. **Avoid rebuilding** unnecessary widgets with Consumer selectors
6. **Optimize images** before storing
7. **Debounce** search queries

## Error Handling

### Try-Catch Pattern

```dart
try {
  final result = await firebaseService.getVehicles(userId);
  // Handle success
} catch (e) {
  print('Error: $e');
  // Handle error
  _errorMessage = e.toString();
  notifyListeners();
}
```

## Debugging

### Enable Logging

```dart
// Firebase operations are logged
logger.i('Operation: success');
logger.e('Operation: error - $error');
logger.w('Operation: warning');
```

### Flutter DevTools

```bash
flutter pub global activate devtools
flutter pub global run devtools
```

## Code Style

### Naming Conventions

- **Classes**: `PascalCase` (e.g., `AuthProvider`)
- **Functions/Variables**: `camelCase` (e.g., `getUserData()`)
- **Constants**: `camelCase` (e.g., `appName`)
- **Enums**: `PascalCase` with lowercase values (e.g., `RequestStatus.pending`)

### Comments

```dart
/// Documentation comment for public APIs
// Regular comment for implementation details

// TODO: feature to implement
// FIXME: bug to fix
// HACK: temporary solution
```

## Best Practices

1. ✅ Always use null safety (`?`)
2. ✅ Handle loading and error states
3. ✅ Dispose resources properly
4. ✅ Use immutable data classes
5. ✅ Keep widgets small (max 500 lines)
6. ✅ Test before committing
7. ✅ Document complex logic
8. ✅ Use meaningful variable names
9. ✅ Avoid magic numbers
10. ✅ Follow DRY principle

## Useful Resources

- [Flutter Documentation](https://flutter.dev/docs)
- [Firebase for Flutter](https://firebase.flutter.dev/)
- [Provider Package](https://pub.dev/packages/provider)
- [Hive Documentation](https://docs.hivedb.dev/)
- [Material Design](https://material.io/design)

## Common Issues & Solutions

### Issue: Hot reload not updating UI

**Solution**: Use `notifyListeners()` in providers

### Issue: Data not persisting locally

**Solution**: Ensure local database is initialized and data is saved

### Issue: Firebase operations failing

**Solution**: Check internet connection and Firebase configuration

### Issue: Memory leaks

**Solution**: Properly dispose controllers and providers

---

**Last Updated**: 2026-04-02
