	
	// css文件中不要使用import
	import '../css/reset.css';
	import '../css/whatever.css';
	import React, {Component} from 'react';
	import ReactDOM, {render} from 'react-dom';
	import FastClick from 'c-fastclick';
	import url from 'c-url';
	import Result from './result/index';
	import Process from './process/index';

	FastClick.attach(document.body);

	class App extends Component {
    	render() {
        	// 标示是否为支付结果页面
        	let inResultPage = !!(url.query('result_code'));
        	return inResultPage ? <Result /> : <Process />;
    	}
	}

	render(<App />, $('#wrap')[0]);
