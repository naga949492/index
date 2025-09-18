import React,{useState} from "react";
import "./App.css";
function App(){
  condt[Count,setcount]=useState(0);
  return(
    <div className="container">
    <h2>Counter Example using useState</h2>
    <p>you clicked{count}times</p>
    <button onClick={()=>setCount(count+1)}>Click Me</button>
    </div>
  );
}
export default App;
