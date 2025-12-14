# Интеграция React Native с Spring Boot бэкендом

## Архитектура взаимодействия

```
React Native App  ←→  Spring Boot API (Port 8080)
     │                       │
     │                       │
AsyncStorage          PostgreSQL Database
(JWT Token)
```

---

## 1. Настройка базового URL

Создайте файл конфигурации для хранения URL вашего API:

### `src/config/api.js`

```javascript
// Для разработки (эмулятор Android использует 10.0.2.2 вместо localhost)
// Для iOS симулятора используйте localhost
// Для физического устройства используйте IP вашего компьютера

const API_BASE_URL = __DEV__ 
  ? Platform.OS === 'android' 
    ? 'http://10.0.2.2:8080/api'  // Android Emulator
    : 'http://localhost:8080/api'  // iOS Simulator
  : 'https://your-production-api.com/api';  // Production

export default API_BASE_URL;
```

**Важно для физических устройств:**
- Используйте IP-адрес вашего компьютера вместо `localhost`
- Убедитесь, что устройство и компьютер в одной сети
- Пример: `http://192.168.1.100:8080/api`

---

## 2. Установка необходимых пакетов

```bash
npm install @react-native-async-storage/async-storage
# или
yarn add @react-native-async-storage/async-storage

# Для iOS (если используете)
cd ios && pod install
```

---

## 3. Создание API сервиса

### `src/services/api.js`

```javascript
import AsyncStorage from '@react-native-async-storage/async-storage';
import API_BASE_URL from '../config/api';

const TOKEN_KEY = '@auth_token';

class ApiService {
  // Получить токен из хранилища
  async getToken() {
    try {
      const token = await AsyncStorage.getItem(TOKEN_KEY);
      return token;
    } catch (error) {
      console.error('Error getting token:', error);
      return null;
    }
  }

  // Сохранить токен
  async saveToken(token) {
    try {
      await AsyncStorage.setItem(TOKEN_KEY, token);
    } catch (error) {
      console.error('Error saving token:', error);
    }
  }

  // Удалить токен (при выходе)
  async removeToken() {
    try {
      await AsyncStorage.removeItem(TOKEN_KEY);
    } catch (error) {
      console.error('Error removing token:', error);
    }
  }

  // Базовый метод для выполнения запросов
  async request(endpoint, options = {}) {
    const token = await this.getToken();
    
    const headers = {
      'Content-Type': 'application/json',
      ...options.headers,
    };

    // Добавляем токен в заголовки, если он есть
    if (token) {
      headers['Authorization'] = `Bearer ${token}`;
    }

    const config = {
      ...options,
      headers,
    };

    try {
      const response = await fetch(`${API_BASE_URL}${endpoint}`, config);
      
      // Парсим JSON ответ
      const data = await response.json();

      // Если статус не успешный, выбрасываем ошибку
      if (!response.ok) {
        throw new Error(data.message || `HTTP error! status: ${response.status}`);
      }

      return data;
    } catch (error) {
      console.error('API request error:', error);
      throw error;
    }
  }

  // GET запрос
  async get(endpoint) {
    return this.request(endpoint, { method: 'GET' });
  }

  // POST запрос
  async post(endpoint, data) {
    return this.request(endpoint, {
      method: 'POST',
      body: JSON.stringify(data),
    });
  }

  // PUT запрос
  async put(endpoint, data) {
    return this.request(endpoint, {
      method: 'PUT',
      body: JSON.stringify(data),
    });
  }

  // DELETE запрос
  async delete(endpoint) {
    return this.request(endpoint, { method: 'DELETE' });
  }
}

export default new ApiService();
```

---

## 4. Создание Auth сервиса

### `src/services/authService.js`

```javascript
import apiService from './api';

class AuthService {
  // Регистрация
  async register(username, email, password) {
    try {
      const response = await apiService.post('/auth/register', {
        username,
        email,
        password,
      });

      // Сохраняем токен
      if (response.token) {
        await apiService.saveToken(response.token);
      }

      return {
        success: true,
        data: response,
      };
    } catch (error) {
      return {
        success: false,
        error: error.message || 'Ошибка регистрации',
      };
    }
  }

  // Вход
  async login(username, password) {
    try {
      const response = await apiService.post('/auth/login', {
        username,
        password,
      });

      // Сохраняем токен
      if (response.token) {
        await apiService.saveToken(response.token);
      }

      return {
        success: true,
        data: response,
      };
    } catch (error) {
      return {
        success: false,
        error: error.message || 'Неверный логин или пароль',
      };
    }
  }

  // Выход
  async logout() {
    await apiService.removeToken();
  }

  // Проверить, авторизован ли пользователь
  async isAuthenticated() {
    const token = await apiService.getToken();
    return token !== null;
  }
}

export default new AuthService();
```

---

## 5. Пример использования в компоненте

### `src/screens/LoginScreen.js`

```javascript
import React, { useState } from 'react';
import {
  View,
  Text,
  TextInput,
  TouchableOpacity,
  StyleSheet,
  Alert,
  ActivityIndicator,
} from 'react-native';
import authService from '../services/authService';

const LoginScreen = ({ navigation }) => {
  const [username, setUsername] = useState('');
  const [password, setPassword] = useState('');
  const [loading, setLoading] = useState(false);

  const handleLogin = async () => {
    if (!username || !password) {
      Alert.alert('Ошибка', 'Заполните все поля');
      return;
    }

    setLoading(true);
    const result = await authService.login(username, password);
    setLoading(false);

    if (result.success) {
      Alert.alert('Успех', 'Вход выполнен успешно', [
        {
          text: 'OK',
          onPress: () => navigation.navigate('Home'),
        },
      ]);
    } else {
      Alert.alert('Ошибка', result.error);
    }
  };

  return (
    <View style={styles.container}>
      <Text style={styles.title}>Вход</Text>
      
      <TextInput
        style={styles.input}
        placeholder="Имя пользователя"
        value={username}
        onChangeText={setUsername}
        autoCapitalize="none"
      />
      
      <TextInput
        style={styles.input}
        placeholder="Пароль"
        value={password}
        onChangeText={setPassword}
        secureTextEntry
      />
      
      <TouchableOpacity
        style={styles.button}
        onPress={handleLogin}
        disabled={loading}
      >
        {loading ? (
          <ActivityIndicator color="#fff" />
        ) : (
          <Text style={styles.buttonText}>Войти</Text>
        )}
      </TouchableOpacity>
      
      <TouchableOpacity onPress={() => navigation.navigate('Register')}>
        <Text style={styles.link}>Нет аккаунта? Зарегистрироваться</Text>
      </TouchableOpacity>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    padding: 20,
    backgroundColor: '#f5f5f5',
  },
  title: {
    fontSize: 32,
    fontWeight: 'bold',
    marginBottom: 30,
    textAlign: 'center',
  },
  input: {
    backgroundColor: '#fff',
    padding: 15,
    borderRadius: 8,
    marginBottom: 15,
    borderWidth: 1,
    borderColor: '#ddd',
  },
  button: {
    backgroundColor: '#007AFF',
    padding: 15,
    borderRadius: 8,
    alignItems: 'center',
    marginTop: 10,
  },
  buttonText: {
    color: '#fff',
    fontSize: 16,
    fontWeight: 'bold',
  },
  link: {
    marginTop: 20,
    textAlign: 'center',
    color: '#007AFF',
  },
});

export default LoginScreen;
```

### `src/screens/RegisterScreen.js`

```javascript
import React, { useState } from 'react';
import {
  View,
  Text,
  TextInput,
  TouchableOpacity,
  StyleSheet,
  Alert,
  ActivityIndicator,
} from 'react-native';
import authService from '../services/authService';

const RegisterScreen = ({ navigation }) => {
  const [username, setUsername] = useState('');
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [loading, setLoading] = useState(false);

  const handleRegister = async () => {
    if (!username || !email || !password) {
      Alert.alert('Ошибка', 'Заполните все поля');
      return;
    }

    if (password.length < 6) {
      Alert.alert('Ошибка', 'Пароль должен быть не менее 6 символов');
      return;
    }

    setLoading(true);
    const result = await authService.register(username, email, password);
    setLoading(false);

    if (result.success) {
      Alert.alert('Успех', 'Регистрация выполнена успешно', [
        {
          text: 'OK',
          onPress: () => navigation.navigate('Home'),
        },
      ]);
    } else {
      Alert.alert('Ошибка', result.error);
    }
  };

  return (
    <View style={styles.container}>
      <Text style={styles.title}>Регистрация</Text>
      
      <TextInput
        style={styles.input}
        placeholder="Имя пользователя"
        value={username}
        onChangeText={setUsername}
        autoCapitalize="none"
      />
      
      <TextInput
        style={styles.input}
        placeholder="Email"
        value={email}
        onChangeText={setEmail}
        keyboardType="email-address"
        autoCapitalize="none"
      />
      
      <TextInput
        style={styles.input}
        placeholder="Пароль"
        value={password}
        onChangeText={setPassword}
        secureTextEntry
      />
      
      <TouchableOpacity
        style={styles.button}
        onPress={handleRegister}
        disabled={loading}
      >
        {loading ? (
          <ActivityIndicator color="#fff" />
        ) : (
          <Text style={styles.buttonText}>Зарегистрироваться</Text>
        )}
      </TouchableOpacity>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    padding: 20,
    backgroundColor: '#f5f5f5',
  },
  title: {
    fontSize: 32,
    fontWeight: 'bold',
    marginBottom: 30,
    textAlign: 'center',
  },
  input: {
    backgroundColor: '#fff',
    padding: 15,
    borderRadius: 8,
    marginBottom: 15,
    borderWidth: 1,
    borderColor: '#ddd',
  },
  button: {
    backgroundColor: '#007AFF',
    padding: 15,
    borderRadius: 8,
    alignItems: 'center',
    marginTop: 10,
  },
  buttonText: {
    color: '#fff',
    fontSize: 16,
    fontWeight: 'bold',
  },
});

export default RegisterScreen;
```

---

## 6. Защищенные запросы (с токеном)

Когда вам нужно сделать запрос к защищенному эндпоинту, токен автоматически добавится в заголовки:

```javascript
import apiService from '../services/api';

// Пример: получение профиля пользователя
const getProfile = async () => {
  try {
    // Токен автоматически добавится в заголовок Authorization
    const profile = await apiService.get('/user/profile');
    return profile;
  } catch (error) {
    if (error.message.includes('401')) {
      // Токен недействителен, нужно перелогиниться
      await authService.logout();
      navigation.navigate('Login');
    }
    throw error;
  }
};
```

---

## 7. Проверка авторизации при старте приложения

### `App.js`

```javascript
import React, { useEffect, useState } from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createStackNavigator } from '@react-navigation/stack';
import authService from './src/services/authService';
import LoginScreen from './src/screens/LoginScreen';
import RegisterScreen from './src/screens/RegisterScreen';
import HomeScreen from './src/screens/HomeScreen';
import { ActivityIndicator, View } from 'react-native';

const Stack = createStackNavigator();

const App = () => {
  const [isAuthenticated, setIsAuthenticated] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    checkAuth();
  }, []);

  const checkAuth = async () => {
    const authenticated = await authService.isAuthenticated();
    setIsAuthenticated(authenticated);
    setLoading(false);
  };

  if (loading) {
    return (
      <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
        <ActivityIndicator size="large" />
      </View>
    );
  }

  return (
    <NavigationContainer>
      <Stack.Navigator>
        {isAuthenticated ? (
          <>
            <Stack.Screen name="Home" component={HomeScreen} />
          </>
        ) : (
          <>
            <Stack.Screen name="Login" component={LoginScreen} />
            <Stack.Screen name="Register" component={RegisterScreen} />
          </>
        )}
      </Stack.Navigator>
    </NavigationContainer>
  );
};

export default App;
```

---

## 8. Обработка ошибок и валидации

Бэкенд возвращает ошибки валидации в следующем формате:

```json
{
  "username": "Username must be between 3 and 20 characters",
  "email": "Email should be valid",
  "password": "Password must be at least 6 characters"
}
```

Пример обработки:

```javascript
const handleRegister = async () => {
  try {
    const result = await authService.register(username, email, password);
    
    if (result.success) {
      // Успех
    } else {
      // Проверяем, это ошибки валидации или общая ошибка
      if (typeof result.error === 'object') {
        // Ошибки валидации
        const errors = Object.values(result.error).join('\n');
        Alert.alert('Ошибка валидации', errors);
      } else {
        // Общая ошибка
        Alert.alert('Ошибка', result.error);
      }
    }
  } catch (error) {
    Alert.alert('Ошибка', 'Произошла ошибка при регистрации');
  }
};
```

---

## 9. Важные замечания

### Безопасность
- ⚠️ Не храните токен в `localStorage` или любом другом легко доступном месте
- ✅ Используйте `AsyncStorage` для хранения токена
- ✅ Токены имеют срок действия 24 часа (настраивается в `application.yml`)
- ⚠️ В продакшене используйте HTTPS

### CORS
- Для мобильных приложений CORS не применяется (React Native не использует браузер)
- Настройки CORS в бэкенде нужны только для веб-клиентов

### Отладка
- Используйте React Native Debugger или Flipper для мониторинга сетевых запросов
- Проверяйте логи в консоли для отладки API запросов

### Производство
- Измените `API_BASE_URL` на ваш продакшн URL
- Используйте переменные окружения для конфигурации
- Настройте обработку ошибок сети (нет интернета, таймауты)

---

## 10. Пример структуры проекта

```
your-react-native-app/
├── src/
│   ├── config/
│   │   └── api.js
│   ├── services/
│   │   ├── api.js
│   │   └── authService.js
│   ├── screens/
│   │   ├── LoginScreen.js
│   │   ├── RegisterScreen.js
│   │   └── HomeScreen.js
│   └── navigation/
│       └── AppNavigator.js
├── App.js
└── package.json
```

