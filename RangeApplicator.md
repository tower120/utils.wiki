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
Applicable collection/range should be Bidirectional iterable for `apply_range(Range&&)`.

It is possible to break iteration by returning `utils::FlowControl::Break` / `utils::FlowControl::Continue`:
```C++
using namespace utils::FlowControl;
iterateWidgets([](IWidget* widget){
    if (!widget) return Break;  // optional flow control
    widget->draw();
    return Continue;
});
```

<details>
  <summary>More Complex example</summary>

```C++
utils::RangeApplicator<int>::Applied iterate(const utils::RangeApplicator<int>& applicator) {
	using namespace ranges;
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
    if (i > 2) return utils::FlowControl::Break;  // optional flow control
    std::cout << i;
    return utils::FlowControl::Continue;
});
iterate({ utils::IterateDirection::Reverse(), [](int i) {
	std::cout << i;
} });
```

</details>


<details>
  <summary>Performance Comparsion</summary>

```C++
#include <range/v3/view/all.hpp>
#include <range/v3/view/iota.hpp>
#include <range/v3/view/any_view.hpp>
#include <range/v3/algorithm/for_each.hpp>

const int list_size = 100'000;

utils::RangeApplicator<const int&>::Applied testApplicator(const utils::RangeApplicator<const int&>& applicator) {
	auto v = view::ints | view::take_exactly(list_size);
	return applicator.apply_range(v);
}

int main()
{	using namespace std;
	using namespace std::chrono;

	{
		using namespace ranges;
		high_resolution_clock::time_point t1 = high_resolution_clock::now();

		int sum = 0;
		any_view<int> v = view::ints | view::take_exactly(list_size);
		ranges::for_each(v, [&](int i){
			sum += i;
		});

		high_resolution_clock::time_point t2 = high_resolution_clock::now();
		auto duration = duration_cast<microseconds>(t2 - t1).count();
		cout << "any_view: " << duration << std::endl;

		std::cout << sum << std::endl;
	}


	{
		high_resolution_clock::time_point t1 = high_resolution_clock::now();

		int sum = 0;
		testApplicator([&](int i) {
			sum += i;
		});

		high_resolution_clock::time_point t2 = high_resolution_clock::now();
		auto duration = duration_cast<microseconds>(t2 - t1).count();
		cout << "Applicator: " << duration << std::endl;

		std::cout << sum << std::endl;
	}

	return 0;
}
```
Output:
```
any_view: 1339
Applicator: 189
```

Approx. 7-9 times faster 
</details>