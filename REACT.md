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