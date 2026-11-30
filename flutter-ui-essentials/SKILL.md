---
name: flutter-ui-essentials
description: Everyday details to get right while writing Flutter UI, such as text fields and forms, dates and numbers, missing values, network images, lists and scrolling, and tap areas. Use before building or changing a Flutter screen, widget, form or list, or when the user invokes /flutter-ui-essentials.
---

# Flutter UI Essentials

Write Flutter UI that follows the rules below.

## How it works

1. Read the rules below before writing any UI code.
2. If the user ran the skill without giving a task, reply with only "Let's Flutter it 🩵" and wait. Do not ask what to build.
3. While writing, apply every rule whose case shows up in the code you write.
4. Only new code and code you are changing. Leave the rest of the app alone.
5. When a rule needs a package, widget, helper or extension, look for one in the app that does the same job and use it. If there is none, add the package or build the piece once, wherever it fits best in the app's structure, then reuse it. When the rule gives the code, use it as is.
6. When done, list the rules you applied and anything you added (packages, widgets, helpers, extensions), one line each.

## Rules

### Lists and scrolling

- Don't wrap a scrollable list with `SafeArea`. It makes the content stop above the system bar instead of scrolling under it. Add `BottomPadding` as the last item instead, or use `BottomPadding.of(context)` as the bottom padding.

```dart
// As the last item
SingleChildScrollView(
  child: Column(
    children: [
      CategoriesList(),
      const BottomPadding(),
    ],
  ),
)

// As the bottom padding
ListView(
  padding: EdgeInsets.only(
    bottom: BottomPadding.of(context),
  ),
)

// The list already has padding: keep it, pass the same number as minimum
SingleChildScrollView(
  padding: const EdgeInsets.all(24).copyWith(
    bottom: BottomPadding.of(context, minimum: 24),
  ),
)
```

```dart
import 'package:flutter/widgets.dart';

class BottomPadding extends StatelessWidget {
  const BottomPadding({super.key});

  static double of(
    BuildContext context, {
    double minimum = 16,
  }) {
    // Get size of the bottom system bar
    final double viewPadding = MediaQuery.viewPaddingOf(context).bottom;

    // Use the system bar size if it's bigger than the minimum,
    // otherwise fall back to the minimum.
    final double height = viewPadding > minimum ? viewPadding : minimum;

    return height;
  }

  @override
  Widget build(BuildContext context) {
    final double height = of(context);

    // Return a box of that height.
    return SizedBox(height: height);
  }
}
```

- When a page contains a horizontal list, don't put horizontal padding on the page's scroll view. That padding cuts the horizontal list off before the screen edge. Leave the page edge to edge, give each section its own horizontal padding, and put the padding of the horizontal list inside the list itself, so its items scroll all the way to the edge.

```dart
SingleChildScrollView(
  // no horizontal padding here
  child: Column(
    children: [
      const Padding(
        padding: EdgeInsets.symmetric(horizontal: 16),
        child: SectionTitle('New arrivals'),
      ),
      SizedBox(
        height: 318,
        child: ListView.separated(
          scrollDirection: Axis.horizontal,
          // the list has its own padding
          padding: const EdgeInsets.symmetric(horizontal: 16),
          itemCount: products.length,
          itemBuilder: (_, int index) {
            return ProductItem(product: products[index]);
          },
          separatorBuilder: (_, _) {
            return const SizedBox(width: 8);
          },
        ),
      ),
    ],
  ),
)
```

- Wrap every list or page that scrolls up and down with `Scrollbar`. If the list has its own `ScrollController`, pass it to both. Skip it for `PageView` and wheel pickers.

```dart
Scrollbar(
  controller: controller,
  child: ListView.builder(
    controller: controller,
    ...
  ),
)
```

- When a page gives its list its own `ScrollController`, wrap the `Scaffold` in a `PrimaryScrollController` with the same controller. On iOS a tap on the status bar scrolls the page to the top. `Scaffold` does that by itself, but it stops working once the list has its own controller, unless you hand that controller over like this.

```dart
PrimaryScrollController(
  controller: _scrollController, // pass here
  child: Scaffold(
    body: ListView(
      controller: _scrollController, // and to the list
      children: [
        // ...
      ],
    ),
  ),
)
```

### Text

- When you show a value that can be missing, never let the user see the word "null" or an empty spot. Use `orPlaceholder()` to show "-" instead, or `isUsable` to hide the widget. A value is missing when it is `null`, an empty string, or the text `"null"` that some backends send.

```dart
// Show a placeholder
Text(
  user.name.orPlaceholder(),
)

// Hide the widget
if (user.profession.isUsable)
  Text(
    user.profession!,
  )

// Not a String: call toString() first
Text(
  order.totalPrice.toString().orPlaceholder(),
)

// Something in the chain can be null: wrap all of it in parentheses
Text(
  (state.cartInfo?.totalPrice?.toString()).orPlaceholder(),
)
```

```dart
extension StringX on String? {
  bool get isUsable {
    return this != null && this!.isNotEmpty && this != 'null';
  }

  String orPlaceholder([String placeholder = '-']) {
    if (!isUsable) return placeholder;

    return this!;
  }
}
```

- Never show a `DateTime` as it prints (`2016-06-24 14:44:00.000`). Format it with the `DateTimeX` helpers below, so the app has one place for date formats and month names come out in the user's language. Pick by where it's shown: full month on a details page, short month in a list, the weekday when the user plans around it, only the time when everything on screen is from today, and "Today" or "Yesterday" for recent dates. Needs the `intl` package, and `await initializeDateFormatting()` once in `main`.

```dart
// 24 July 2016, 14:44
Text(
  order.createdAt.formattedDateTime(languageCode),
)

// 24 Jul 2016
Text(
  order.createdAt.formattedDate(languageCode),
)

// Today · Yesterday · 24 Jul 2016
Text(
  message.sentAt.formattedDayOrDate(languageCode),
)
```

```dart
import 'package:intl/intl.dart';

extension DateTimeX on DateTime? {
  // 24 July 2016, 14:44
  String formattedDateTime(String languageCode) {
    if (this == null) return 'N/A';

    return DateFormat('d MMMM yyyy, HH:mm', languageCode).format(this!);
  }

  // 24 Jul 2016
  String formattedDate(String languageCode) {
    if (this == null) return 'N/A';

    return DateFormat('d MMM yyyy', languageCode).format(this!);
  }

  // Friday, 24 July
  String formattedWeekdayDate(String languageCode) {
    if (this == null) return 'N/A';

    return DateFormat('EEEE, d MMMM', languageCode).format(this!);
  }

  // 14:44
  String get formattedTime {
    if (this == null) return 'N/A';

    return DateFormat('HH:mm').format(this!);
  }

  // Today · Yesterday · 24 Jul 2016
  String formattedDayOrDate(String languageCode) {
    if (this == null) return 'N/A';

    if (isToday) return 'Today';
    if (isYesterday) return 'Yesterday';

    return formattedDate(languageCode);
  }

  // 2016-07-24, for requests only
  String get formattedForBackend {
    if (this == null) return '';

    return DateFormat('yyyy-MM-dd').format(this!);
  }

  bool get isToday {
    if (this == null) return false;

    final DateTime now = DateTime.now();

    return this!.year == now.year &&
        this!.month == now.month &&
        this!.day == now.day;
  }

  bool get isYesterday {
    if (this == null) return false;

    final DateTime yesterday = DateTime.now().subtract(
      const Duration(days: 1),
    );

    return this!.year == yesterday.year &&
        this!.month == yesterday.month &&
        this!.day == yesterday.day;
  }
}
```

- When you show a number that answers "how much" or "how many" (a price, a count, views, a balance), format it: `1,234,567`, not `1234567`. Use the helpers below, they follow the user's region. Don't format numbers that answer "which one", like an order number, an ID or a year. Needs the `intl` package.

```dart
// 1,234,567
Text(
  results.length.humanizedCount(),
)

// $1,234.50
Text(
  order.total.humanizedCurrency('USD'),
)

// 1.23M
Text(
  video.views.humanizedCompact(),
)
```

```dart
import 'package:intl/intl.dart';

extension NumX on num {
  String humanizedCount({
    int? decimalDigits,
  }) {
    return NumberFormat.decimalPatternDigits(
      decimalDigits: decimalDigits,
    ).format(this);
  }

  String humanizedCurrency(String code) {
    return NumberFormat.simpleCurrency(
      name: code,
    ).format(this);
  }

  String humanizedCompact() {
    return NumberFormat.compact().format(this);
  }
}
```

- When you show a number that changes on screen (a timer, a counter, a live price) or numbers stacked in a column (a table, a list of totals), give the text tabular figures. They make every digit the same width, so the text doesn't shake as digits change, and columns line up. Don't use them for a number inside a sentence, it looks too spaced out there.

```dart
Text(
  '00:48',
  style: TextStyle(
    fontFeatures: [
      FontFeature.tabularFigures(),
    ],
  ),
)
```

### Images

- Show network images with `BetterNetworkImage`, never with plain `Image.network`. It shows a grey box while the image loads, fades the image in, and shows a small broken image icon if loading fails. It also saves the image on the device, so it doesn't download again on the next app open. Pass `width` when you know it, so a big photo isn't loaded at full size for a small spot. Needs the `image_fade` and `extended_image` packages. If the app already uses `cached_network_image`, adapt to that: use `CachedNetworkImageProvider(url)` in place of `ExtendedNetworkImageProvider`.

```dart
BetterNetworkImage(
  user.avatarUrl,
  width: 48,
  height: 48,
)
```

```dart
import 'package:extended_image/extended_image.dart';
import 'package:flutter/material.dart';
import 'package:image_fade/image_fade.dart';

class BetterNetworkImage extends StatelessWidget {
  const BetterNetworkImage(
    this.url, {
    super.key,
    this.width,
    this.height,
    this.fit = BoxFit.cover,
  });

  final String url;
  final double? width;
  final double? height;
  final BoxFit fit;

  @override
  Widget build(BuildContext context) {
    ImageProvider image = ExtendedNetworkImageProvider(
      url,
      cache: true,
    );

    // unpack at the size it's shown, not the size it was uploaded
    if (width != null) {
      final double dpr = MediaQuery.devicePixelRatioOf(context);

      image = ResizeImage(
        image,
        width: (width! * dpr).round(),
      );
    }

    return ImageFade(
      image: image,
      width: width,
      height: height,
      fit: fit,
      placeholder: Container(
        color: Colors.grey.shade100,
      ),
      errorBuilder: (context, exception) {
        return Container(
          color: Colors.grey.shade100,
          child: Icon(
            Icons.broken_image_outlined,
            size: 20,
            color: Colors.grey.shade400,
          ),
        );
      },
    );
  }
}
```

- Give every network image its size before it loads. An image has no height until it arrives, so everything below it jumps down when it shows up. Three ways to do it: wrap it in `AspectRatio` when you know the shape, give it a `width` and `height` when you know the exact size, or put it in `Expanded` inside a parent with a fixed height. `fit` doesn't reserve space, and a width alone doesn't either.

```dart
// You know the shape
AspectRatio(
  aspectRatio: 16 / 9,
  child: BetterNetworkImage(url),
)

// You know the exact size
BetterNetworkImage(
  url,
  width: 48,
  height: 48,
)

// The parent has a fixed height
SizedBox(
  height: 320,
  child: Column(
    children: [
      Expanded(
        child: BetterNetworkImage(url),
      ),
      // title, price, button
    ],
  ),
)
```

### Text fields

- Set `keyboardType` and `autofillHints` on every text field to match what it collects. The user gets the right keyboard, and the phone offers to fill in their own email, phone number or address with one tap. Don't set `keyboardType` on a field with more than one line, like a comment or a message: Flutter already gives those a keyboard whose return key adds a new line.
  - Email: `TextInputType.emailAddress` and `AutofillHints.email`
  - Phone: `TextInputType.phone` and `AutofillHints.telephoneNumber`
  - Full name: `TextInputType.name` and `AutofillHints.name`. For a first name use `AutofillHints.givenName`, for a last name `AutofillHints.familyName`
  - Address: `TextInputType.streetAddress` and `AutofillHints.fullStreetAddress`
  - Web address: `TextInputType.url` and `AutofillHints.url`
  - Code from an SMS: `TextInputType.number` and `AutofillHints.oneTimeCode`
  - Whole number, like a quantity: `TextInputType.number`, no hint
  - Amount of money: `TextInputType.numberWithOptions(decimal: true)`, no hint

```dart
TextField(
  keyboardType: TextInputType.emailAddress,
  autofillHints: const [
    AutofillHints.email,
  ],
)
```

- In a form, set `textInputAction` on every field. All fields but the last get `TextInputAction.next`, so the keyboard's action key moves to the next field. The last one gets `TextInputAction.done` and submits the form in `onFieldSubmitted`, with the same method the submit button calls. When the form has one clear action, name the key after it: `search`, `send` or `go`. Leave multiline fields alone, their key must add a new line.

```dart
TextFormField(
  textInputAction: TextInputAction.next,
),
TextFormField(
  textInputAction: TextInputAction.next,
),
TextFormField(
  textInputAction: TextInputAction.done,
  onFieldSubmitted: (_) => _submit(),
),
```

- When a scrolling page has a text field in it (a form, a search page), set `keyboardDismissBehavior` to `onDrag` on the list. The keyboard then closes when the user starts to scroll, because scrolling means they are done typing and want to see the rest. Don't do it on a chat screen: there the user scrolls up to read old messages while still writing.

```dart
ListView(
  keyboardDismissBehavior: ScrollViewKeyboardDismissBehavior.onDrag,
  children: [
    // your fields
  ],
)
```

- On a page with text fields, before you open a bottom sheet, dialog or picker, close the keyboard with `FocusManager.instance.primaryFocus?.unfocus()`. Without it, the keyboard comes back and the old field gets focus again when the sheet closes, even though the user had moved on. Don't use `FocusScope.of(context).unfocus()` for this.

```dart
CustomDropdown(
  title: 'City',
  value: selectedCity,
  onTap: () async {
    // close the keyboard first
    FocusManager.instance.primaryFocus?.unfocus();

    // then open the picker
  },
)
```

- Turn autocorrect off on fields where the user doesn't type sentences: name, email, username, promo and referral codes, tracking numbers, IBAN. Otherwise the keyboard changes what was typed into a dictionary word and the app saves wrong data. Don't add `enableSuggestions: false`, on Android it turns the field into a password field. Keep autocorrect on where the user writes real sentences, like comments, messages, reviews and bios.

```dart
TextField(
  autocorrect: false,
)
```

- Set up a name field so wrong input can't be typed, in place of showing an error after submit. Block digits, a space at the start and double spaces, and limit the length to 50. Don't allow only `a-z`: that blocks letters like ş, ə, é, the apostrophe in O'Brien and the hyphen in double surnames. Use `TextCapitalization.words` for capitals, never a formatter, or "de Jong" breaks. Call `trim()` when saving. For a surname use `AutofillHints.familyName`.

```dart
TextField(
  maxLength: 50,
  inputFormatters: [
    // No digits.
    FilteringTextInputFormatter.deny(
      RegExp('[0-9]'),
    ),
    // No leading space.
    FilteringTextInputFormatter.deny(
      RegExp(r'^\s'),
    ),
    // Collapse double spaces into one.
    FilteringTextInputFormatter.deny(
      RegExp(r'\s\s'),
      replacementString: ' ',
    ),
  ],
  textCapitalization: TextCapitalization.words,
  keyboardType: TextInputType.name,
  autofillHints: const [
    AutofillHints.givenName,
  ],
  autocorrect: false,
  decoration: const InputDecoration(
    labelText: 'First name',
    // Hide the "0/50" counter.
    counterText: '',
  ),
)
```

- On a login or sign up form, wrap the fields in an `AutofillGroup` and give each field its `autofillHints`. The password manager can then fill email and password with one tap. For sign up and reset password, use `AutofillHints.newPassword`, so the phone offers a strong password. Set `onDisposeAction` to `cancel` and call `TextInput.finishAutofillContext()` only after sign in succeeds, so the phone offers to save the login only when it was correct.

```dart
AutofillGroup(
  onDisposeAction: AutofillContextAction.cancel,
  child: Column(
    children: [
      TextField(
        autofillHints: const [
          AutofillHints.username,
          AutofillHints.email,
        ],
        keyboardType: TextInputType.emailAddress,
      ),
      TextField(
        autofillHints: const [
          AutofillHints.password,
        ],
        obscureText: true,
      ),
    ],
  ),
)

// After sign in succeeds
final bool success = await auth.signIn(email, password);
if (success) {
  TextInput.finishAutofillContext();
  // navigate away
}
```

### Taps

- Every `GestureDetector` with an `onTap` gets `behavior: HitTestBehavior.opaque`. Without it only the visible parts of the child take the tap, like the icon and the text in a row, and the gaps and padding between them do nothing. Use `HitTestBehavior.translucent` only when a widget behind it should get the tap too.

```dart
GestureDetector(
  behavior: HitTestBehavior.opaque,
  onTap: () {},
  child: Row(
    children: [
      Icon(Icons.settings),
      SizedBox(width: 12),
      Text('Settings'),
    ],
  ),
)
```
