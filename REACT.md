## REACT INSTALL
```
npm create vite@latest mijn-react-test -- --template react
```

```
npm install
```
```
npm run dev
```

## EERSTE TEST
```
import { useState } from 'react'
import './App.css'

function App() {
  const [text, setText] = useState("")

return (
  <div>
    <h2>Typ iets:</h2>
    <input 
      type="text" 
      value={text}
      onChange={(e) => setText(e.target.value)}
    />
    <p>Jij schreef: {text}</p>
  </div>
)

}

export default App
```
![image](https://github.com/user-attachments/assets/287dcb0b-35d2-4cf9-9e62-bbae0ac39d43)

## MAP STRUCTUUR
![image](https://github.com/user-attachments/assets/b9bfde30-7cd7-44ee-88c7-8810633d5aaa)
![image](https://github.com/user-attachments/assets/6f1ca50b-b314-49f5-a296-9d28f14c1874)

```
import { useState } from 'react'
import './App.css'
import Header from  './componenten/Header'

function App() {
  const [text, setText] = useState("");

  return (
    <>
      <Header />
      <div>
        <h2>Typ iets:</h2>
        <input 
          type="text" 
          value={text}
          onChange={(e) => setText(e.target.value)}
        />
        <p>Jij schreef: {text}</p>
      </div>
    </>
  );
}


export default App
```

