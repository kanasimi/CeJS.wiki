## i18n (Internationalization) / l10n (Localization)

### test 1:

	CeL.gettext.use_domain('TW');

	CeL.assert([ '載入中…', CeL.gettext('Loading..') ]);
	CeL.assert([ '已載入 20%…', CeL.gettext('Loading %1%..', 20) ]);


### test 2:

設定欲轉換的文字格式。

	CeL.gettext.set_text({
		'%n1 smart ways to spend %c2' : '%n1個花%c2的聰明方法'
	}, 'Traditional Chinese');
	
test it with 貨幣/currency:

	CeL.assert([ '十個花新臺幣柒萬圓整的聰明方法',
			CeL.gettext('%n1 smart ways to spend %c2', 10, 70000) ]);
	
	CeL.assert([ '二十五個花新臺幣捌拾億捌萬圓整的聰明方法',
			CeL.gettext('%n1 smart ways to spend %c2', 25, 8000080000) ]);
	
	CeL.assert([ '四萬〇三十五個花新臺幣伍佰玖拾捌萬陸仟玖佰貳拾捌圓整的聰明方法',
			CeL.gettext('%n1 smart ways to spend %c2', 40035, 5986928) ]);


### test 3:

	CeL.gettext.conversion['smart way'] = [ 'no %n', '1 %n', '%d %ns' ];
	// You can also use this:
	CeL.gettext.conversion['smart way'] = function(count) {
		var pattern = [ 'no %n', '1 %n', '%d %ns' ];
		return pattern[count < pattern.length ? count : pattern.length - 1]
				.replace(/%n/, 'smart way').replace(/%d/, count);
	};
	
	CeL.gettext.set_text({
		'%smart way@1 to spend %c2' : '%n1個花%c2的聰明方法'
	}, 'TW');
	
	CeL.gettext.use_domain('正體中文');
	CeL.assert([ '十個花新臺幣柒萬圓整的聰明方法',
			CeL.gettext('%smart way@1 to spend %c2', 10, 70000) ]);
	
	CeL.gettext.use_domain('en-US', true);
	CeL.assert([ '10 smart ways to spend US$70,000',
			CeL.gettext('%smart way@1 to spend %c2', 10, 70000) ]);