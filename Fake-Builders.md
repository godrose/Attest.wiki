# Overview

The fake builders provide a straightforward way of arranging the calls to the underlying fake object

# Motivation

The whole concept of builders is tightly linked to the `Builder` pattern and allows us to consume the fake objects in more generic way. This enables scenarios like `Fake Builder` and `Fake Provider` which are extremely useful during testing and fake data layer creation. The resulting class is equally reusable in both greatly reducing the amount of code needed to implement such scenarios.

# Possible usage

```
public class UserDto
    {
        public string Username { get; set; }
        public string Fullname { get; set; }
    }

public interface ILoginProvider
    {
        UserDto GetUser(string username, string password);
    }

public class LoginProviderBuilder : FakeBuilderBase<ILoginProvider>.WithInitialSetup
    {
        private readonly Dictionary<string, UserDto> _users = new Dictionary<string, UserDto>();

        private readonly Dictionary<string, string> _passwords = new Dictionary<string, string>();

        public static LoginProviderBuilder CreateBuilder() => new LoginProviderBuilder();

        private LoginProviderBuilder()
        {

        }

        public LoginProviderBuilder WithUser(UserDto user, string password)
        {
            return WithUserImpl(user, password);
        }

        public LoginProviderBuilder WithUser(string username, string password)
        {
            var user = new UserDto
            {
                Username = username,
                Fullname = username
            };
            return WithUserImpl(user, password);
        }

        private LoginProviderBuilder WithUserImpl(UserDto user, string password)
        {
            _users.Add(user.Username, user);
            _passwords.Add(user.Username, password);
            return this;
        }

        protected override IServiceCall<ILoginProvider> CreateServiceCall(
            IHaveNoMethods<ILoginProvider> serviceCallTemplate) => serviceCallTemplate
            .AddMethodCallWithResult<string, string, UserDto>(
                t => t.GetUser(It.IsAny<string>(), It.IsAny<string>()),
                (r, n, p) => r.Complete(GetUser));

        private UserDto GetUser(string username, string password)
        {
            if (_passwords.TryGetValue(username, out var p))
            {
                if (p != password)
                {
                    throw new AuthenticationException("Wrong password");
                }

                return _users[username];
            }

            throw new AuthenticationException("Username not found");
        }
    }

internal sealed class FakeLoginProvider : FakeProviderBase<LoginProviderBuilder, ILoginProvider>, ILoginProvider
    {
        private readonly LoginProviderBuilder _loginProviderBuilder;

        public FakeLoginProvider(
            LoginProviderBuilder loginProviderBuilder,
            ILoginContainer loginContainer)
        {
            _loginProviderBuilder = loginProviderBuilder;
            foreach (var user in loginContainer.Users)
            {
                _loginProviderBuilder.WithUser(user.Key, user.Value);
            }
        }

        UserDto ILoginProvider.GetUser(string username, string password) =>
            GetService(() => _loginProviderBuilder, b => b).GetUser(username, password);
    }
```

Let's understand what's going on here:

* First there's a builder class which contains the logic of arranging the fake, picking the right callback and invoking it when the correspondent method is called
* This builder actually is a wrapper around the interface that is injected into consuming classes - `IDataProvider`. The consumers actually call the fake without knowing and thus depend only on contracts/abstractions allowing us to substitute those at any given moment.
* Moreover the very same builder could be used during testing. You should just inject the initial data and invoke the `Build` method to get an instance of the injected interface - `IDataProvider`. **The behavior stays the same**. **No extra code is needed**.