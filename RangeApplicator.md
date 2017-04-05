class `utils::RangeApplicator<T>`

defined in `RangeApplicator.h`

You need type erased range/iterators? Like [boost::any_range](http://www.boost.org/doc/libs/1_54_0/libs/range/doc/html/range/reference/ranges/any_range.html), or [ranges::views::any_view](https://ericniebler.github.io/range-v3/structranges_1_1v3_1_1any__view.html)? But want them as efficient as possible (no heap allocation, as less virtual calls as possible).

`RangeApplicator` allow to iterate items in collection with just one virtual call per iteration (instead at least 3 in `boost::any_range`) and no heap-allocation at all.

Example:
```C++
using namespace utils;

struct IWidgetComposition{
   virtual RangeApplicator<IWidget*>::Applied iterateWidgets(const RangeApplicator<IWidget*>&);

   void draw(){
      iterateWidgets([](IWidget* widget){
         widget->draw();
      });
   }
};

struct Concrete : IWidgetComposition{
    std::vector<IWidget*> widgets;

    virtual RangeApplicator<IWidget*>::Applied iterateWidgets(const RangeApplicator<IWidget*>& applicator) {
       return applicator.apply_range(widgets);   // widgets can be ANY iterable type;
    }
}
```

Pay attention to returned type `Applied` - this allow you to be sure that you didn't forget to call `apply_range`.
Applicable collection/range should be Bidirectional iterable.


<details>
  <summary>More Complex example</summary>

```C++
utils::RangeApplicator<int>::Applied iterate(const utils::RangeApplicator<int>& applicator) {
	using namespace utils::IterateDirection;
	return applicator.apply_match(
		[](Forward) {
			return view::all(list);
		}
		,[](Reverse) {
			return view::reverse( view::all(list) );
		}
	);
	return applicator.apply_range(list);
	return applicator.apply_range(list, view::reverse(list) );
}
iterate([](int i){
	std::cout << i; 
});
iterate({ utils::IterateDirection::Reverse(), [](int i) {
	std::cout << i;
} });
iterate(utils::IterateDirection::Reverse() | [](int i) {
	std::cout << i;
} );
```

</details>


