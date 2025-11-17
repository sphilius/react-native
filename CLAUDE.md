# CLAUDE.md - AI Assistant Guide for Mappedin React Native Samples

**Last Updated:** 2025-11-17
**Repository:** Mappedin React Native Samples
**Purpose:** Guide for AI assistants working with this codebase

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflows](#development-workflows)
4. [Key Conventions](#key-conventions)
5. [Common Tasks](#common-tasks)
6. [Testing Strategy](#testing-strategy)
7. [AI Assistant Guidelines](#ai-assistant-guidelines)
8. [Troubleshooting](#troubleshooting)

---

## Repository Overview

### Purpose

This repository contains **educational sample applications** demonstrating Mappedin SDK integration for React Native. It is NOT a production application but a reference implementation for developers.

### Key Characteristics

- **Type:** Sample/Example Repository
- **Primary Language:** TypeScript (100%)
- **Platforms:** iOS and Android
- **Primary Use Case:** Developer education and onboarding
- **License:** MIT
- **Maintained by:** Mappedin (MappedIn organization)

### Critical Context

**Always remember:**
1. This is a sample repository - code should be exemplary and educational
2. Demo credentials are hardcoded - this is intentional for easy testing
3. There are TWO separate projects (v4 and v5) - **always work in the correct one**
4. SDK v5 examples are the PRIMARY focus - v4 is legacy
5. Changes should maintain the educational nature and clarity of examples

---

## Codebase Structure

### Repository Layout

```
react-native/
├── SDKv5_Examples/               # PRIMARY - Current SDK examples
│   └── PlaygroundSamples/        # Main project (React Native 0.73.5)
│       ├── src/
│       │   ├── App.tsx           # Navigation container (React Navigation 6)
│       │   └── examples/         # 13 self-contained example screens
│       ├── android/              # Android native code (Gradle, Kotlin)
│       ├── ios/                  # iOS native code (CocoaPods, Xcode)
│       ├── __tests__/            # Jest tests
│       ├── .bundle/              # Ruby bundler config
│       ├── Gemfile               # Ruby deps for CocoaPods
│       ├── package.json          # Dependencies
│       ├── tsconfig.json         # TypeScript config
│       ├── babel.config.js       # Babel config
│       ├── metro.config.js       # Metro bundler config
│       ├── jest.config.js        # Jest config
│       ├── .eslintrc.js          # ESLint rules
│       ├── .prettierrc.js        # Prettier config
│       └── README.md             # Setup instructions
│
├── SDKv4_Examples/               # LEGACY - Deprecated examples
│   └── typescript-example/       # Legacy project (React Native 0.63.4)
│       └── [similar structure]
│
├── README.md                     # Main documentation
├── LICENSE                       # MIT License
└── [this file: CLAUDE.md]        # AI assistant guide
```

### Primary Working Directory

**99% of work happens here:**
```
SDKv5_Examples/PlaygroundSamples/
```

**Navigate here for most tasks:**
```bash
cd SDKv5_Examples/PlaygroundSamples
```

### Example Files Structure

Each example in `src/examples/` follows this pattern:

```typescript
// Example: src/examples/ExampleName.tsx
import React, {useRef} from 'react';
import {View, StyleSheet} from 'react-native';
import {MapView, MapViewStore} from '@mappedin/react-native-sdk';

// 1. Mappedin credentials (consistent across all examples)
const options = {
  venue: 'mappedin-demo-mall',
  clientId: '5eab30aa91b055001a68e996',
  clientSecret: 'RJyRXKcryCMy4erZqqCbuB1NbR66QTGNXVE0x3Pg6oCIlUR1',
};

// 2. Main component (functional component with hooks)
export default function ExampleName() {
  const mapView = useRef<MapViewStore>(null);

  return (
    <View style={styles.container}>
      <MapView
        ref={mapView}
        options={options}
        onFirstMapLoaded={() => {
          // Initialization logic
        }}
        onClick={(event) => {
          // Interaction logic
        }}
      />
    </View>
  );
}

// 3. Styles (using StyleSheet.create)
const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
});
```

---

## Development Workflows

### 1. Local Development Setup

**Prerequisites:**
- Node.js >=18
- Ruby >=2.6.10 (for iOS CocoaPods)
- Xcode (for iOS development)
- Android Studio (for Android development)
- CocoaPods 1.13-1.15 (iOS)

**Initial Setup:**
```bash
# Navigate to project
cd SDKv5_Examples/PlaygroundSamples

# Install JavaScript dependencies
npm install
# or
yarn install

# Install iOS dependencies
cd ios
pod install
cd ..

# Start Metro bundler
npm start

# In separate terminal - run on platform
npm run ios
# or
npm run android
```

### 2. Adding a New Example

**Step-by-step process:**

1. **Create Example File**
   ```bash
   # Create in src/examples/
   touch src/examples/NewFeature.tsx
   ```

2. **Write Example Code**
   ```typescript
   // Follow the standard example pattern (see structure above)
   // Keep code focused and concise (40-200 lines)
   // Add helpful comments explaining SDK usage
   ```

3. **Add to Navigation**
   ```typescript
   // In src/App.tsx
   import NewFeature from './examples/NewFeature';

   // Add to Stack.Screen list
   <Stack.Screen
     name="NewFeature"
     component={NewFeature}
     options={{title: 'New Feature'}}
   />
   ```

4. **Update Documentation**
   ```markdown
   # In README.md - add to sample table
   | PlaygroundSamples - NewFeature | Description of what it demonstrates | [Link](https://developer.mappedin.com/...) |
   ```

5. **Test Thoroughly**
   ```bash
   # Test on both platforms
   npm run ios
   npm run android
   ```

6. **Add Tests** (when test suite is expanded)
   ```typescript
   // In __tests__/NewFeature.test.tsx
   ```

### 3. Updating Dependencies

**Safe update process:**

```bash
# 1. Check what's outdated
npm outdated

# 2. Create a branch for updates
git checkout -b update-dependencies

# 3. Update one dependency at a time
npm update @mappedin/react-native-sdk

# 4. Test thoroughly
npm run ios
npm run android

# 5. Run tests
npm test

# 6. Run linter
npm run lint

# 7. Commit and document changes
git commit -m "chore: update @mappedin/react-native-sdk to vX.Y.Z"
```

**Major version updates:**
- Read migration guides first
- Update examples to use new APIs
- Test ALL examples, not just affected ones
- Update documentation

### 4. Code Review Checklist

Before submitting changes:

- [ ] Code follows existing example patterns
- [ ] TypeScript types are properly defined
- [ ] ESLint passes: `npm run lint`
- [ ] Prettier formatted: `npx prettier --write .`
- [ ] Examples work on iOS
- [ ] Examples work on Android
- [ ] Documentation updated (README.md)
- [ ] No console errors or warnings
- [ ] Demo credentials still work
- [ ] Code is educational and well-commented

### 5. Release Process

**Currently:** No formal release process (sample repository)

**If implementing:**
1. Update version in package.json
2. Update CHANGELOG.md
3. Tag release in git
4. Update documentation

---

## Key Conventions

### TypeScript

**Configuration:**
- Extends `@react-native/typescript-config`
- Strict mode enabled
- Target: ES2020

**Type Patterns:**
```typescript
// Use explicit types for SDK objects
const venue: Venue | undefined = mapView.current?.venue;
const map: Map | undefined = mapView.current?.currentMap;

// Type event handlers
onClick={(event: {polygons: Polygon[], position: Position}) => {
  // ...
}}

// Use React.FC sparingly, prefer explicit function declarations
export default function ExampleName() { }
```

### Component Structure

**Standard pattern for examples:**
1. Imports
2. Constants (credentials, configurations)
3. Component definition
4. Event handlers (inside component)
5. Return JSX
6. Styles (outside component)

**Example:**
```typescript
import React, {useRef} from 'react';
import {View, StyleSheet} from 'react-native';

const options = { /* credentials */ };

export default function Example() {
  const mapView = useRef<MapViewStore>(null);

  const handleClick = (event) => {
    // Handler logic
  };

  return (
    <View style={styles.container}>
      {/* JSX */}
    </View>
  );
}

const styles = StyleSheet.create({
  container: {flex: 1},
});
```

### Styling

**Use StyleSheet.create:**
```typescript
const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
  button: {
    padding: 10,
    backgroundColor: '#007AFF',
  },
});
```

**Avoid:**
- Inline styles (except for dynamic values)
- External CSS
- Third-party styling libraries (keep examples simple)

### Naming Conventions

**Files:**
- PascalCase for components: `RenderMap.tsx`, `ABWayfinding.tsx`
- camelCase for utilities: `helpers.ts`, `constants.ts`

**Components:**
- PascalCase: `RenderMap`, `SearchComponent`
- Default exports for example screens
- Named exports for utilities

**Variables:**
- camelCase: `mapView`, `currentMap`, `venueData`
- UPPER_SNAKE_CASE for constants: `API_KEY`, `DEFAULT_ZOOM`

**Types/Interfaces:**
- PascalCase: `MapOptions`, `VenueConfig`

### SDK Integration Patterns

**MapView Ref Pattern:**
```typescript
const mapView = useRef<MapViewStore>(null);

// Access in handlers
mapView.current?.setPolygonColor(polygon, color);
```

**Credentials Pattern:**
```typescript
const options: TGetVenueOptions = {
  venue: 'mappedin-demo-mall',
  clientId: '5eab30aa91b055001a68e996',
  clientSecret: 'RJyRXKcryCMy4erZqqCbuB1NbR66QTGNXVE0x3Pg6oCIlUR1',
};
```

**Event Handler Pattern:**
```typescript
<MapView
  onFirstMapLoaded={() => {
    // Called once when map initially loads
    // Use for initialization
  }}
  onClick={(event) => {
    // Called on user interaction
    const {polygons, position} = event;
  }}
/>
```

### Comments

**Use comments for:**
- Explaining SDK-specific behavior
- Educational notes for developers
- Non-obvious logic

**Example:**
```typescript
// Set the camera to focus on the polygon
// This will animate the camera movement over 1000ms
mapView.current?.cameraManager.focusOn({
  polygons: [polygon],
  duration: 1000,
});
```

**Avoid:**
- Obvious comments: `// Set color to red`
- Commented-out code
- TODO comments (use GitHub issues instead)

---

## Common Tasks

### Task 1: Update Mappedin SDK

```bash
cd SDKv5_Examples/PlaygroundSamples

# Check current version
npm list @mappedin/react-native-sdk

# Update to latest
npm update @mappedin/react-native-sdk

# Or specific version
npm install @mappedin/react-native-sdk@6.4.0

# Reinstall iOS dependencies
cd ios && pod install && cd ..

# Test all examples
npm run ios
npm run android
```

**Post-update checklist:**
- [ ] Review SDK changelog for breaking changes
- [ ] Test all 13 examples
- [ ] Update any deprecated API calls
- [ ] Update documentation if APIs changed

### Task 2: Fix Linting Errors

```bash
# Check for errors
npm run lint

# Auto-fix where possible
npm run lint -- --fix

# Format with Prettier
npx prettier --write "src/**/*.{ts,tsx}"
```

### Task 3: Add TypeScript Type

```typescript
// Create types in component or separate file
interface CustomMarkerOptions {
  title: string;
  description?: string;
  position: Position;
}

// Use in component
const createMarker = (options: CustomMarkerOptions) => {
  // Implementation
};
```

### Task 4: Debug iOS Build Issues

```bash
# Clean build
cd ios
rm -rf Pods Podfile.lock
pod install
cd ..

# Clean React Native cache
rm -rf node_modules
npm install

# Clean Metro cache
npm start -- --reset-cache

# Clean Xcode derived data
rm -rf ~/Library/Developer/Xcode/DerivedData
```

### Task 5: Debug Android Build Issues

```bash
# Clean Gradle cache
cd android
./gradlew clean
cd ..

# Clean React Native cache
rm -rf node_modules
npm install

# Start fresh
npm start -- --reset-cache
npm run android
```

### Task 6: Test on Physical Device

**iOS:**
```bash
# List available devices
xcrun xctrace list devices

# Run on specific device
npm run ios -- --device "Device Name"
```

**Android:**
```bash
# List connected devices
adb devices

# Run on specific device
npm run android -- --deviceId=DEVICE_ID
```

---

## Testing Strategy

### Current State

**Minimal testing:**
- 1 basic smoke test in `__tests__/App.test.tsx`
- Jest configured with `react-native` preset

### Test Structure

```typescript
// __tests__/ExampleName.test.tsx
import React from 'react';
import {render} from '@testing-library/react-native';
import ExampleName from '../src/examples/ExampleName';

describe('ExampleName', () => {
  it('renders correctly', () => {
    const {getByTestId} = render(<ExampleName />);
    expect(getByTestId('map-view')).toBeTruthy();
  });
});
```

### Running Tests

```bash
# Run all tests
npm test

# Run in watch mode
npm test -- --watch

# Run with coverage
npm test -- --coverage

# Run specific test
npm test -- ExampleName.test.tsx
```

### Future Testing Goals

**Recommended test coverage:**
- [ ] Unit tests for each example component
- [ ] Integration tests for SDK interactions
- [ ] Snapshot tests for UI consistency
- [ ] E2E tests for critical user flows (optional)

---

## AI Assistant Guidelines

### When Working with This Codebase

#### DO:

1. **Maintain Educational Quality**
   - Keep code simple and readable
   - Add explanatory comments
   - Follow established patterns
   - Make examples self-contained

2. **Respect Project Structure**
   - Work in `SDKv5_Examples/PlaygroundSamples` by default
   - Keep examples isolated in `src/examples/`
   - Follow existing file naming conventions
   - Maintain consistent code organization

3. **Prioritize Compatibility**
   - Test on both iOS and Android
   - Ensure React Native compatibility
   - Maintain TypeScript type safety
   - Follow React Native best practices

4. **Document Changes**
   - Update README.md when adding examples
   - Add comments explaining SDK usage
   - Update this CLAUDE.md if workflows change
   - Link to official Mappedin guides

5. **Verify Changes**
   - Run `npm run lint` before committing
   - Test example on both platforms
   - Check for console errors/warnings
   - Verify demo credentials still work

#### DON'T:

1. **Don't Break Educational Value**
   - Don't add unnecessary complexity
   - Don't use advanced patterns unless demonstrating them
   - Don't add production-level error handling (keep simple)
   - Don't add features not related to Mappedin SDK

2. **Don't Modify Without Testing**
   - Don't change SDK integration without testing
   - Don't update dependencies without checking all examples
   - Don't modify native code without platform testing
   - Don't commit code that doesn't run

3. **Don't Mix Concerns**
   - Don't mix v4 and v5 code
   - Don't add external dependencies unless necessary
   - Don't add state management libraries (use hooks)
   - Don't add navigation complexity

4. **Don't Ignore Conventions**
   - Don't skip linting
   - Don't use different code formatting
   - Don't bypass TypeScript types with `any`
   - Don't use deprecated React Native APIs

5. **Don't Modify Credentials**
   - Don't change demo venue credentials
   - Don't add environment variables for simple examples
   - Don't add authentication complexity
   - Keep credentials visible for educational purposes

### Code Generation Guidelines

**When generating new example code:**

```typescript
// ✅ GOOD: Clear, educational, follows pattern
export default function FeatureName() {
  const mapView = useRef<MapViewStore>(null);

  return (
    <View style={styles.container}>
      <MapView
        ref={mapView}
        options={options}
        onFirstMapLoaded={() => {
          // Initialize feature with clear comment
          const polygon = mapView.current?.venue?.locations[0]?.polygons[0];
          if (polygon) {
            mapView.current?.setPolygonColor(polygon, '#FF0000');
          }
        }}
      />
    </View>
  );
}
```

```typescript
// ❌ BAD: Complex, unclear, doesn't follow pattern
const FeatureName: React.FC = () => {
  const [state, dispatch] = useReducer(reducer, initialState);
  const mapView = useContext(MapContext);

  useEffect(() => {
    async function init() {
      try {
        const data = await fetchData();
        dispatch({type: 'SET_DATA', payload: data});
      } catch (error) {
        handleError(error);
      }
    }
    init();
  }, []);

  return <ComplexComponent {...props} />;
};
```

### Handling Ambiguity

**When user requests are unclear:**

1. **Ask clarifying questions:**
   - "Should this be a new example or modify an existing one?"
   - "Do you want this in SDK v5 or v4 examples?"
   - "Should this follow the existing pattern or demonstrate a new approach?"

2. **Default to SDK v5:**
   - If not specified, assume SDKv5_Examples/PlaygroundSamples
   - Mention this assumption in your response

3. **Preserve simplicity:**
   - When in doubt, keep it simple
   - Educational value over production complexity
   - Ask before adding dependencies

### Error Handling in Examples

**Keep error handling minimal but present:**

```typescript
// ✅ GOOD: Simple, educational error handling
onFirstMapLoaded={() => {
  const location = mapView.current?.venue?.locations[0];
  if (!location) {
    console.log('No locations found in venue');
    return;
  }
  // Continue with logic
}}
```

```typescript
// ❌ BAD: Over-engineered for sample code
onFirstMapLoaded={() => {
  try {
    const location = mapView.current?.venue?.locations[0];
    if (!location) {
      throw new Error('LOCATION_NOT_FOUND');
    }
    // Logic with extensive try/catch
  } catch (error) {
    if (error instanceof LocationError) {
      errorReporter.log(error);
    } else {
      // Complex error handling
    }
  }
}}
```

---

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: "Metro bundler not found"

**Solution:**
```bash
# Clear cache and restart
rm -rf node_modules
npm install
npm start -- --reset-cache
```

#### Issue 2: "Pod install fails" (iOS)

**Solution:**
```bash
cd ios
rm -rf Pods Podfile.lock
pod deintegrate
pod install
cd ..
```

If still failing:
```bash
# Update CocoaPods
sudo gem install cocoapods

# Clean Ruby bundle
rm -rf .bundle vendor
bundle install
cd ios && pod install && cd ..
```

#### Issue 3: "Android build fails"

**Solution:**
```bash
# Clean Gradle
cd android
./gradlew clean
cd ..

# Clean all caches
rm -rf node_modules
npm install
npm start -- --reset-cache
```

#### Issue 4: "TypeScript errors"

**Solution:**
```bash
# Regenerate TypeScript declarations
rm -rf node_modules
npm install

# Check TypeScript version
npm list typescript

# Verify tsconfig.json extends @react-native/typescript-config
```

#### Issue 5: "Demo credentials not working"

**Current demo credentials:**
```typescript
{
  venue: 'mappedin-demo-mall',
  clientId: '5eab30aa91b055001a68e996',
  clientSecret: 'RJyRXKcryCMy4erZqqCbuB1NbR66QTGNXVE0x3Pg6oCIlUR1',
}
```

**If not working:**
- Check Mappedin SDK version compatibility
- Verify network connectivity
- Contact Mappedin support for credential renewal

#### Issue 6: "React Navigation errors"

**Solution:**
```bash
# Ensure all peer dependencies are installed
npm install react-native-screens react-native-safe-area-context

# For iOS
cd ios && pod install && cd ..

# Verify imports in App.tsx
```

#### Issue 7: "ESLint errors"

**Solution:**
```bash
# Auto-fix where possible
npm run lint -- --fix

# Format with Prettier
npx prettier --write "src/**/*.{ts,tsx}"

# Check specific file
npm run lint -- src/examples/ExampleName.tsx
```

### Platform-Specific Issues

**iOS Simulator:**
- Ensure Xcode is installed and updated
- Open Xcode and accept license if needed
- Select simulator: `npm run ios -- --simulator="iPhone 15"`

**Android Emulator:**
- Ensure Android Studio is installed
- Create AVD (Android Virtual Device)
- Start emulator before running: `npm run android`

---

## Reference Links

### Official Documentation

- [Mappedin Developer Portal](https://developer.mappedin.com/)
- [React Native SDK Guides](https://developer.mappedin.com/react-native-sdk/getting-started)
- [React Native SDK API Docs](https://docs.mappedin.com/react-native-sdk-api/v5/latest/)
- [React Native Documentation](https://reactnative.dev/)
- [TypeScript Documentation](https://www.typescriptlang.org/)

### Internal Documentation

- [README.md](./README.md) - Main repository documentation
- [UPDATES.md](./UPDATES.md) - Repository status and roadmap
- [PlaygroundSamples README](./SDKv5_Examples/PlaygroundSamples/README.md) - Setup guide

### Key Files

- `SDKv5_Examples/PlaygroundSamples/src/App.tsx` - Navigation setup
- `SDKv5_Examples/PlaygroundSamples/src/examples/*` - All example implementations
- `SDKv5_Examples/PlaygroundSamples/package.json` - Dependencies
- `SDKv5_Examples/PlaygroundSamples/tsconfig.json` - TypeScript config

---

## Version History

### v1.0.0 - 2025-11-17

- Initial creation of CLAUDE.md
- Documented codebase structure
- Defined development workflows
- Established key conventions
- Added AI assistant guidelines
- Created troubleshooting guide

---

**Maintained by:** Claude AI Assistant
**For questions or updates:** Modify this file and commit changes
**Last comprehensive review:** 2025-11-17
