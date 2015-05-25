Asta4js is designed to work with JQuery which will handle the user actions and communication with servers.

## force data synchronize

Not only JQuery, but also all extra libraries which are used to change values of binding targets, the force data synchronization is necessary:

```javascript
$("#toggle-all").click(function(){
  $scope.data.list.forEach(function(t){
    t.complete = $scope.uiControlData.allCompleted;
  });
  Aj.sync();
});
```

"Aj.sync()" is a helper function to notify Asta4js to perform force synchronization from model to DOM, which is necessary after all the operations which changed the status/value of current page except the following sync-awared situations built-in by framework.

## built-in event binding via JQuery

Developers can use the built-in event binding api to avoid explicit calling of "Aj.sync()". The built-in binding apis are basically the simple wrapping of JQuery's event apis:

```javascript
//static binding on global operations
$scope.snippet("#todoapp")
  .bind("#new-todo", "keypress",  function(e){
    ...
  }).bind("#toggle-all", "click", function(){//mark all complete/uncomplete
    ...
  }).bind("#clear-completed", "click", function(){//clear all completed
    ...
  });

//dynamical binding generated array items
$scope.snippet("#todoapp")
  .on("dblclick", ".x-todo-item", function(){//double click to edit
    ...
  }).on("blur", ".x-todo-item", function(){//blur to exit edit
    ...
  }).on("keypress", ".x-todo-item", function(e){//enter to exit edit
    ...
  }).on("click", ".destroy", function(){ //click to destroy current item
    ...
  });
```

See the real sample of [TodoApp](https://github.com/astamuse/asta4js/blob/master/examples/todoApp/todoApp.js)

## delay actions

The automatically 2-way binding may become complicated if we change the variables' value in event handlers, to simplify the situation, developers can delay on operations by "Aj.delay()" which is basically a wrapper of "window.setTimeout" with some helpful specification:

```javascript
Aj.delay = function(callback, timeout, delayMoreCycles){...}
```

- Aj.sync() will be invoked implicitly
- delay cycles can be specified to make warranties that all the value changes has finished.


```javascript
$("#toggle-all").click(function(){
  Aj.delay(function(){
    $scope.data.list.forEach(function(t){
      t.complete = $scope.uiControlData.allCompleted;
    });
  });
});
```

## ajax via JQuery

Asta4js will configure the JQuery to invoke "Aj.sync()" automatically after all the ajax requests, so you can just simply use JQuery's ajax apis in standard way:

```javascript
//data initialization
$.ajax({
  type: "get",
  url: "test.json",
}).done(function(data){
  $scope.data.list = data;
});
```

If you want to disable the automacially "Aj.sync()" calling, add the following configuration to your document ready handler:

```javascript
Aj.config.autoSyncAfterJqueryAjax = false;
```


