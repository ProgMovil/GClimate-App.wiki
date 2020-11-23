const[clima,setclima]=useState(null);                   //Hook para obtener el clima
const [error, setError] = useState(false);              //Hook para detección de errores
const [search,setSearch]=useState("");                  //Hook para la busqueda
let city=null;                                          //Variable que guarda la ciudad
let don2 = `https:${clima.current.condition.icon}`;     //Variable que guarda la url completa del icono

