**Install VSCode Extension:**

Chrome debugger and Simple React Snippets

Install React Debugger for chrome extension for more debugging


React- Training:

WebSocket for chat apps, trading.

VirtualDOM resides in memory

Redux: state management framework

JavaScript functional programming

Functions can be assigned to variables, or can be passed a args, or can be returned by another function.

Use babel if u want es6 to be run on all browsers.

Task managers: web pack, gulp etc ..webpack is popular

Default class or functions when exported doesn’t need to use the same name while importing.

This keyword in arrow function refers to the context of its parent block.

Pref order high to low: const,let,var

Web pack does importing, minifying etc tasks

Web pack

 plugins:

  Hot mule development

 Production: 

Occurence order
Deduce …

Chrome extension:

Redux dev tools
React Deve tools

JSX is the part of code in the render method within return statement.


Prop Types is compile time interface to enforce type check:


Difference between class level variables and state:

State would trigger update of view by calling render again.Calling setState inside render method causes infinite loop.


Component State:
Use setState method if you want to modify state variables outside constructor

Calling setState inside render method causes infinite loop.

Super keyword should be used when you use state variables.

Do not use jquery with react programming.avoid.


React Hooks:

Redux:

Data flows in one direction in circular fashion

It gives app global state

Do not overuse redux.

hello@finnovative.io

Ionic framework does build native apps for iOS and android but it runs them in web container. Whereas react native can compile as native apps..

Create app demo : 

Npx create-react-app


Components:

add folder in src - > as “components”
In your component folder e.g. header folder you can define index.js and you simply import folder instead of  header,js file


componentDidMount(){
Axis.get(‘https://pokeapi.co/api/v2/pokemon').then((resp)=>{
This.setState({pokemons: resp.data})
}

renderPokemons(){
Return this.state.pokemons.map((Pokemon) = > {

   Return 
<div>
  Pokemon.name
</div>
}

render(){

Return (
<div>
{this.renderPokemons()}
</div>
)
}


Material-ui js lib for reacts



Questions:

Website hosting

Middleware


Your company website is react too ?


