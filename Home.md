Welcome to the cheetsheet wiki!
-

heres a quick cheat for sql joins:
-

src = http://forums.phpfreaks.com/topic/258881-when-is-a-left-table-left-and-a-right-table-right/

It's their position relative to the JOIN.

FROM tableA JOIN tableB
tableA is the left table
tableB is the right table.

When you specify LEFT, RIGHT, or INNER join it determines what happens when rows don't match up.

For an INNER JOIN if a match can't be found in tableB for a row in table A then the row is dropped from the result set.  Likewise only rows from tableB that match a row in tableA are kept, the others are dropped.

For a LEFT join then all the rows from the LEFT table (tableA) are returned.  If a matching row cannot be found in the right table, those columns are filled will NULL values.

For a RIGHT join then all the rows from the RIGHT table (tableB) are returned.  If a matching row cannot be found in the left table, those columns are filled with NULL values.

There's also a  CROSS JOIN where all the rows from both tables are kept.  There's no condition for this type of join, each row from tableA is matched up to all rows in table B.

temp react code
-

<script type='text/jsx'>

			var CgStoryContainer = React.createClass({
				getInitialState: function() {
					return {
						stories: [
							{
								header: 'one'
							},
							{
								header: 'two'
							},
							{
								header: 'three'
							}
						]
					};
				},
				render: function() {
					var stories = this.state.stories.map(function(story) {
						return(<CgStory header={story.header} />);
					});
					return(
						<div>
							{stories}
						</div>
					);
				}
			});

			var CgStory = React.createClass({

				render:function() {
					return(
						<div className='cg-story'>
							<header>{this.props.header}</header>
							<article></article>
							<footer></footer>
						</div>
					);
				}
			});

			var CgStoriesForm = React.createClass({
				getInitialState: function() {
					return {
						headInput: '',
						bodyInput: '',
						inputs: [
							{
								name: 'head',
								getVal: this.getHeadInputVal,
								handleOnChange: this.updateHeadInput
							},
							{
								name: 'body',
								getVal: this.getBodyInputVal,
								handleOnChange: this.updateBodyInput
							},

						]
					}
				},
				getHeadInputVal: function() {
					return this.state.headInput;
				},
				getBodyInputVal: function() {
					return this.state.bodyInput;
				},
				updateHeadInput: function(val) {
					this.setState({
						headInput: val
					});
				},
				updateBodyInput: function(val) {
					this.setState({
						bodyInput: val
					});
				},
				handleSubmit: function() {
					console.log('head: ' + this.state.headInput + ' body: ' + this.state.bodyInput);
				},
				handleClear: function() {
					this.setState({
						headInput: '',
						bodyInput: ''
					});
				},
				render: function() {
					return(
						<Form inputs={this.state.inputs} handleSubmit={this.handleSubmit} handleClear={this.handleClear}/>
					);
				}
			});

			var Form = React.createClass({
				clearInputs: function() {
					this.setState({
						firstInputValue: '',
						secondInputValue: ''
					});
					this.props.handleClear();
				},
				render: function() {
					var inputs = this.props.inputs.map(function(input) {
						return(
							<FormInput handleOnChange={input.handleOnChange} getVal={input.getVal} />
						);
					});
					return (
						<div>
							{inputs}
							<button onClick={this.props.handleSubmit}>submit</button>
							<button onClick={this.clearInputs}>clear</button>
						</div>
					);
				}
			});
			var FormInput = React.createClass({
				getInitialState: function() {
					return {
						thisval: ''
					}
				},
				handleOnChange: function(e) {
					var value = e.target.value;
					this.setState({
						thisval: value
					});
					this.props.handleOnChange(value);
				},
				render: function() {
					return (
						<div>
							<input type='text' value={this.props.getVal()} onChange={this.handleOnChange} />
						</div>
					);
				}
			});

			React.render(<CgStoriesForm />, document.getElementById('form-hook'));
			React.render(<CgStoryContainer />, document.getElementById('box-hook'));
		</script>