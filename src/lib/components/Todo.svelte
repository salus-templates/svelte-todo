<script lang="ts">
	let todos: { id: number; text: string; completed: boolean }[] = [];
	let newTodo = '';

	function addTodo() {
		if (newTodo.trim() !== '') {
			todos = [...todos, { id: Date.now(), text: newTodo, completed: false }];
			newTodo = '';
		}
	}

	function handleKeydown(event: KeyboardEvent) {
		if (event.key === 'Enter') {
			addTodo();
		}
	}

	function removeTodo(id: number) {
		todos = todos.filter((todo) => todo.id !== id);
	}

	function toggleCompletion(id: number) {
		todos = todos.map((todo) => {
			if (todo.id === id) {
				return { ...todo, completed: !todo.completed };
			}
			return todo;
		});
	}
</script>

<div class="todo-app">
	<h1>Todo</h1>
	<div class="input-container">
		<input type="text" bind:value={newTodo} on:keydown={handleKeydown} placeholder="Add a new todo" />
		<button on:click={addTodo}>Add</button>
	</div>
	<ul>
		{#each todos as todo (todo.id)}
			<li class:completed={todo.completed}>
				<input type="checkbox" checked={todo.completed} on:change={() => toggleCompletion(todo.id)} />
				<span>{todo.text}</span>
				<button on:click={() => removeTodo(todo.id)}>Remove</button>
			</li>
		{/each}
	</ul>
</div>

<style>
	.todo-app {
		max-width: 400px;
		margin: 2rem auto;
		padding: 1rem;
		border: 1px solid #ccc;
		border-radius: 5px;
	}
	.input-container {
		display: flex;
		margin-bottom: 1rem;
	}
	input[type='text'] {
		flex: 1;
		padding: 0.5rem;
	}
	button {
		padding: 0.5rem 1rem;
	}
	ul {
		list-style: none;
		padding: 0;
	}
	li {
		display: flex;
		align-items: center;
		padding: 0.5rem 0;
	}
	li.completed span {
		text-decoration: line-through;
		color: #aaa;
	}
	li span {
		flex: 1;
		margin: 0 0.5rem;
	}
</style>
